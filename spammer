# main.py
import discord
import requests
import re
import threading
import time
import asyncio

TOKEN = "PUT-YOUR-ROTATED-TOKEN-HERE"
DELAY = 3.0
REQ_TIMEOUT = 10
MAX_CONSECUTIVE_FAILS = 5

# ---------------------------------------------------------------- state
ACCOUNTS  = {}   # label -> {"cookie", "csrf", "id", "proxy"}
PROXIES   = {}   # label -> "http://user:pass@host:port"
WHITELIST = set()
JOBS      = {}   # job_key -> {"running", "stop", "sent", "fail", "thread", ...}
STATE_LOCK = threading.Lock()
OWNER_ID  = None

# ================================================================ roblox side
def make_session(proxy_url=None):
    s = requests.Session()
    if proxy_url:
        s.proxies = {"http": proxy_url, "https": proxy_url}
    return s

def get_csrf(session, cookie):
    try:
        r = session.post("https://auth.roblox.com/v2/logout",
                         cookies={".ROBLOSECURITY": cookie}, timeout=REQ_TIMEOUT)
        return r.headers.get("x-csrf-token")
    except requests.RequestException:
        return None

def verify_cookie(session, cookie):
    """Returns (ok, user_id_or_error). Never logs the cookie."""
    try:
        r = session.get("https://users.roblox.com/v1/users/authenticated",
                        cookies={".ROBLOSECURITY": cookie}, timeout=REQ_TIMEOUT)
        if r.status_code == 200:
            return True, r.json().get("id")
        return False, f"HTTP {r.status_code}"
    except requests.RequestException as e:
        return False, type(e).__name__

def send_message(session, cookie, csrf, user_id, text):
    """Returns (ok, new_csrf_or_status)."""
    headers = {
        "Content-Type": "application/json",
        "x-csrf-token": csrf or "",
        "User-Agent": "Mozilla/5.0",
    }
    body = {
        "message": text,
        "chatMode": "MessageAndReply",
        "decorators": [],
        "userId": user_id,
    }
    try:
        r = session.post("https://chat.roblox.com/v2/send-message",
                         headers=headers, cookies={".ROBLOSECURITY": cookie},
                         json=body, timeout=REQ_TIMEOUT)
    except requests.RequestException as e:
        return False, type(e).__name__
    new_csrf = r.headers.get("x-csrf-token")
    if r.status_code == 200:
        return True, new_csrf
    return False, r.status_code

# ================================================================ job runner
def job_loop(job_key, text, account_labels):
    job = JOBS[job_key]
    with STATE_LOCK:
        accounts = [ACCOUNTS[l] for l in account_labels if l in ACCOUNTS]

    if not accounts:
        with STATE_LOCK:
            job["running"] = False
        return

    sessions = {label: make_session(ACCOUNTS[label]["proxy"])
                for label in account_labels if label in ACCOUNTS}
    fails_per_acc = {label: 0 for label in account_labels}

    i = 0
    while not job["stop"]:
        label = account_labels[i % len(account_labels)]
        i += 1
        if label not in ACCOUNTS:
            continue
        acc = ACCOUNTS[label]
        session = sessions[label]

        if not acc["csrf"] or not acc["id"]:
            ok, val = verify_cookie(session, acc["cookie"])
            if ok:
                acc["id"] = val
                acc["csrf"] = get_csrf(session, acc["cookie"])
            else:
                with STATE_LOCK:
                    job["fail"] += 1
                fails_per_acc[label] += 1
                if fails_per_acc[label] >= MAX_CONSECUTIVE_FAILS:
                    with STATE_LOCK:
                        job["stop"] = True
                time.sleep(DELAY)
                continue

        ok, val = send_message(session, acc["cookie"], acc["csrf"], acc["id"], text)
        with STATE_LOCK:
            if ok:
                job["sent"] += 1
                fails_per_acc[label] = 0
                if val:
                    acc["csrf"] = val
            else:
                job["fail"] += 1
                fails_per_acc[label] += 1
                if val == 403:
                    acc["csrf"] = get_csrf(session, acc["cookie"])
                if fails_per_acc[label] >= MAX_CONSECUTIVE_FAILS:
                    job["stop"] = True

        time.sleep(DELAY)

    with STATE_LOCK:
        job["running"] = False

# ================================================================ discord side
intents = discord.Intents.default()
intents.message_content = True
client = discord.Client(intents=intents)

def is_allowed(user):
    return user.id in WHITELIST or user.id == OWNER_ID

def parse_args(content):
    parts = content.split(None, 1)
    cmd = parts[0].lower() if parts else ""
    arg = parts[1].strip() if len(parts) > 1 else ""
    return cmd, arg

@client.event
async def on_ready():
    global OWNER_ID
    print(f"Logged in as {client.user} (id {client.user.id})")
    if OWNER_ID is None:
        app = await client.application_info()
        OWNER_ID = app.owner.id
        print(f"Owner set to {OWNER_ID}")

@client.event
async def on_message(msg: discord.Message):
    if msg.author.bot or not msg.content.startswith("!"):
        return
    cmd, arg = parse_args(msg.content)
    print(f"[{msg.author}] {cmd}")

    if cmd == "!ping":
        return await msg.channel.send("pong")

    if not is_allowed(msg.author):
        return await msg.channel.send("⛔ Not whitelisted.")

    # --- whitelist --------------------------------------------------------
    if cmd == "!whitelist":
        if not WHITELIST:
            return await msg.channel.send("Whitelist is empty.")
        names = []
        for uid in WHITELIST:
            try:
                u = await client.fetch_user(uid)
                names.append(f"{u} (`{uid}`)")
            except discord.NotFound:
                names.append(f"`{uid}` (unknown)")
        return await msg.channel.send("**Whitelisted:**\n" + "\n".join(names)[:1900])

    if cmd == "!adduser":
        m = re.search(r"<@!?(\d+)>", arg)
        if not m:
            return await msg.channel.send("Usage: `!adduser @user`")
        WHITELIST.add(int(m.group(1)))
        return await msg.channel.send(f"✅ Added <@{m.group(1)}> to whitelist.")

    if cmd == "!deluser":
        m = re.search(r"<@!?(\d+)>", arg)
        if not m:
            return await msg.channel.send("Usage: `!deluser @user`")
        WHITELIST.discard(int(m.group(1)))
        return await msg.channel.send(f"✅ Removed <@{m.group(1)}> from whitelist.")

    # --- proxies ----------------------------------------------------------
    if cmd == "!addproxy":
        parts = arg.split(None, 1)
        if len(parts) < 2:
            return await msg.channel.send(
                "Usage: `!addproxy <label> <url>`\n"
                "Example: `!addproxy p1 http://user:pass@1.2.3.4:8080`")
        label, url = parts[0], parts[1].strip()
        if not re.match(r"^https?://", url):
            return await msg.channel.send("❌ Proxy URL must start with `http://` or `https://`.")
        PROXIES[label] = url
        return await msg.channel.send(f"✅ Proxy `{label}` stored.")

    if cmd == "!delproxy":
        label = arg.strip()
        if label not in PROXIES:
            return await msg.channel.send(f"❌ No proxy `{label}`.")
        del PROXIES[label]
        return await msg.channel.send(f"✅ Proxy `{label}` removed.")

    if cmd == "!proxies":
        if not PROXIES:
            return await msg.channel.send("No proxies stored.")
        lines = [f"`{k}` → {v.split('@')[-1]}" for k, v in PROXIES.items()]
        return await msg.channel.send("**Proxies:**\n" + "\n".join(lines)[:1900])

    # --- accounts ---------------------------------------------------------
    if cmd == "!addaccount":
        parts = arg.split(None, 1)
        if not parts:
            return await msg.channel.send(
                "Usage: `!addaccount <cookie> [proxy_label]`")
        cookie = parts[0].strip("`'\" ")
        if not cookie.startswith("_|WARNING"):
            return await msg.channel.send(
                "❌ That doesn't look like a `.ROBLOSECURITY` cookie. "
                "It must start with `_|WARNING`.")
        proxy_label = parts[1].strip() if len(parts) > 1 else None
        proxy_url = PROXIES.get(proxy_label) if proxy_label else None
        if proxy_label and not proxy_url:
            return await msg.channel.send(f"❌ Proxy `{proxy_label}` not found.")

        label = f"acct{len(ACCOUNTS)+1}"
        session = make_session(proxy_url)
        ok, val = await asyncio.to_thread(verify_cookie, session, cookie)
        if not ok:
            return await msg.channel.send(f"❌ Cookie rejected (`{val}`). Try a fresh one.")
        csrf = await asyncio.to_thread(get_csrf, session, cookie)
        with STATE_LOCK:
            ACCOUNTS[label] = {
                "cookie": cookie, "csrf": csrf, "id": val, "proxy": proxy_url,
            }
        try:
            await msg.delete()
        except (discord.Forbidden, discord.NotFound):
            pass
        return await msg.channel.send(
            f"✅ Account `{label}` added (Roblox id `{val}`"
            + (f", proxy `{proxy_label}`" if proxy_label else ", no proxy")
            + ").")

    if cmd == "!delaccount":
        label = arg.strip()
        if label not in ACCOUNTS:
            return await msg.channel.send(f"❌ No account `{label}`.")
        del ACCOUNTS[label]
        return await msg.channel.send(f"✅ Account `{label}` removed.")

    if cmd == "!accounts":
        if not ACCOUNTS:
            return await msg.channel.send("No accounts stored.")
        lines = []
        for k, v in ACCOUNTS.items():
            proxy = "proxy" if v["proxy"] else "direct"
            lines.append(f"`{k}` (id `{v['id']}`, {proxy})")
        return
        return await msg.channel.send("**Accounts:**\n" + "\n".join(lines)[:1900])

    # --- botting ----------------------------------------------------------
    if cmd == "!start":
        # usage: !start <message text>
        text = arg.strip()
        if not text:
            return await msg.channel.send("Usage: `!start <message>`")
        with STATE_LOCK:
            if not ACCOUNTS:
                return await msg.channel.send("❌ No accounts. Add one with `!addaccount`.")
            job_key = f"job{len(JOBS)+1}"
            JOBS[job_key] = {"running": True, "stop": False,
                             "sent": 0, "fail": 0, "text": text, "key": job_key}
            labels = list(ACCOUNTS.keys())
        t = threading.Thread(target=job_loop,
                             args=(job_key, text, labels), daemon=True)
        JOBS[job_key]["thread"] = t
        t.start()
        return await msg.channel.send(
            f"▶️ Started `{job_key}` with {len(labels)} account(s). "
            f"Stop with `!stop {job_key}`.")

    if cmd == "!stop":
        if not arg.strip():
            with STATE_LOCK:
                running = [k for k, j in JOBS.items() if j["running"]]
            if not running:
                return await msg.channel.send("No running jobs.")
            for k in running:
                JOBS[k]["stop"] = True
            return await msg.channel.send(f"🛑 Stopping {len(running)} job(s): {', '.join(running)}")
        job_key = arg.strip()
        if job_key not in JOBS:
            return await msg.channel.send(f"❌ No job `{job_key}`.")
        JOBS[job_key]["stop"] = True
        return await msg.channel.send(f"🛑 Stopping `{job_key}`.")

    if cmd == "!status":
        with STATE_LOCK:
            if not JOBS:
                return await msg.channel.send("No jobs yet.")
            lines = []
            for k, j in JOBS.items():
                state = "▶️ running" if j["running"] else "⏹ stopped"
                lines.append(
                    f"`{k}` — {state} — ✅ {j['sent']} sent, ❌ {j['fail']} failed")
            return await msg.channel.send("**Jobs:**\n" + "\n".join(lines)[:1900])

    if cmd == "!jobs":
        with STATE_LOCK:
            running = [k for k, j in JOBS.items() if j["running"]]
        if not running:
            return await msg.channel.send("No running jobs.")
        return await msg.channel.send(f"**Running:** {', '.join(f'`{k}`' for k in running)}")

    if cmd == "!clearjobs":
        with STATE_LOCK:
            stopped = [k for k, j in JOBS.items() if not j["running"]]
            for k in stopped:
                del JOBS[k]
        return await msg.channel.send(f"🧹 Cleared {len(stopped)} finished job(s).")

    if cmd == "!help":
        return await msg.channel.send(
            "**Commands**\n"
            "`!ping` — check if the bot is alive\n"
            "`!help` — this message\n"
            "`!whitelist` — list whitelisted users\n"
            "`!adduser @user` / `!deluser @user` — manage whitelist\n"
            "`!addproxy <label> <url>` / `!delproxy <label>` / `!proxies` — manage proxies\n"
            "`!addaccount <cookie> [proxy_label]` / `!delaccount <label>` / `!accounts` — manage accounts\n"
            "`!start <message>` — start a job sending <message> from all accounts\n"
            "`!stop [job]` — stop one or all jobs\n"
            "`!status` — job progress\n"
            "`!jobs` — list running jobs\n"
            "`!clearjobs` — remove finished jobs from memory")

# ================================================================ run

if __name__ == "__main__":
    client.run(TOKEN)
