# MSN Chat IRCx Server & MSN Chat Client

A classic MSN Chat style server and client pair, built in Python.
Nostalgic rooms, IRCx commands, emoticons, hammers and private chat —
the old-school community chat experience, running on your own server.

---

## CONTENTS

1. Overview
2. MSN Chat IRCx Server
3. MSN Chat Client
4. Web Chat
5. Roles and Hammers
6. Emoticons
7. Configuration
8. Putting It On A Website
9. Security Checklist
10. Testing
11. Notes

---

## 1. OVERVIEW

- **Server:** MSN Chat IRCx Server 1.0
- **Client:** MSN Chat Client 1.0
- **Default room:** %#Lobby
- **Default chat port:** 6667
- **Web chat port:** 8080
- **Language:** Python
- **Style:** Classic MSN Chat — butterfly, emoticons, gold/brown hammers

The client connects straight into %#Lobby. There is no main IRC
status window. Private messages open in their own windows, and
other rooms can be joined from the Rooms list or with /join.

---

## 2. MSN CHAT IRCX SERVER

### Start
Double-click:

    start-msn-chat-ircx-server.bat

### Features
- IRCx chat server with rooms/channels
- Default room %#Lobby
- Nickname + password login
- Guest, registered and staff accounts
- Guide / Admin / Sysop staff levels
- Room owners and hosts
- Private messages
- MOTD and server description
- Built-in web chat
- Remote control console GUI
- Live password changes
- Clone limits and filtering options
- TLS support
- IPv4 / IPv6 options
- Database-backed accounts/settings
- mIRC icon script included: msn-chat-icons.mrc

### Console
The server console is titled:

    MSN Chat IRCx Server - Remote Control [server]

Console pages include:
- Status
- General Settings
- Server Ports
- About
- Role icon legend

### Server IP and Port
In General Settings you can edit:
- Server IP
- Server Port

In Server Ports you can add, edit and remove listener rows:
- Port
- Bound IP
- Type

Port changes apply LIVE while the server is running:
- The new listener opens before the old one closes
- Existing users stay connected
- New users connect on the new port
- Old/removed ports refuse new connections
- Extra ports can be added and removed live
- If the new port is already in use, the server rolls back,
  keeps the old listener running, disconnects nobody,
  and shows an error in the console

Restart-needed settings:
- Admin-type listener rows
- TLS settings
- Web chat / admin ports
- Backlog
- IPv4/IPv6 toggles
- Database path

---

## 3. MSN CHAT CLIENT

### Start
Double-click:

    start-msn-chat-client.bat

### Connect Screen
- Butterfly logo
- Nickname field
- Password field
- Status line
- No host/port fields in the UI
- Password is never stored

### Straight To Lobby
On connect, the client auto-joins %#Lobby.
The Lobby window is the main window:

    MSN Chat Client — %#Lobby

Lobby includes:
- Menus: File / View / Services / Admin / Help
- Toolbar: Rooms, Join Room, Private Msg, Services,
  Away, Settings, Disconnect
- Room topic
- Message area
- Nicklist with role icons/hammers
- Message input
- Emoticon picker
- Status line

Server/MOTD lines go to the status line.
Service replies go to the Services window.
Private windows open separately.
Other rooms open in their own windows.
Disconnect, or closing Lobby, returns to the connect screen.
Parting or being kicked from Lobby keeps the main window
with a /join %#Lobby hint.

### Client Features
- 69 classic-style emoticons
- Emoticon picker and inline rendering
- Gold owner hammer / brown host hammer in nicklist
- Private messages
- Away status
- Sounds and PM flash/beep options
- Timestamps
- Optional chat logging
- Ignore list
- Auto-reconnect
- Font size setting
- Settings dialog that saves to config.json

---

## 4. WEB CHAT

The server includes a built-in web chat titled MSN Chat.
Visitors connect in the browser with nickname + password
and land in %#Lobby with butterfly, hammers and emoticons,
matching the desktop client experience.

Embed it in a website page with:

    <iframe src="https://chat.newagepimping.com"
            width="100%" height="700"></iframe>

Or link straight to the web chat address.

---

## 5. ROLES AND HAMMERS

- Gold hammer = room owner
  Polished diagonal gold mallet, star medallion,
  dark walnut handle, sparkle. Readable down to 16px.
- Brown hammer = room host
  Exact same design as the gold hammer, finished in
  polished copper-brown with tan highlights.
- Butterfly = classic MSN-style branding, also the (M) emoticon
- Staff levels: Guide, Admin, Sysop

Hammers appear in:
- Server console / About / legend / nicklist
- Desktop client nicklist, messages and About
- Web chat

---

## 6. EMOTICONS

- 69 emoticons, redrawn in classic MSN style
- Glossy yellow faces, thin brown outline, rosy cheeks
- Same codes/names throughout
- (M) = butterfly
- Examples: Hot sunglasses, Angel halo, Devil horns,
  nerd glasses, party hat, coffee, beer, rose, camera,
  cat/dog, phone, music note, star, clock, pizza, car,
  umbrella, computer, money, cake, heart, gift, filmstrip,
  light bulb, half-moon, envelope, soccer ball, airplane,
  island, mobile, lightning

Emoticons appear in the picker, inline in messages,
and in the Help chart.

---

## 7. CONFIGURATION

### Client config.json
Beside the client. Loaded on startup, created with
defaults if missing. Edit server_ip/server_port to
point the client at any server, then restart the client.

    {
      "server_ip": "127.0.0.1",
      "server_port": 6667,
      "use_tls": false,
      "default_room": "%#Lobby",
      "nickname": "",
      "auto_join_lobby": true,
      "show_emoticons": true,
      "show_timestamps": true,
      "sounds": true,
      "flash_on_pm": true,
      "log_chats": false,
      "font_size": 10,
      "reconnect": true,
      "show_join_part": true,
      "beep_on_pm": true,
      "beep_on_mention": true,
      "auto_open_pm": true,
      "ignore_list": []
    }

Public server example:
- server_ip: chat.newagepimping.com
- server_port: 6697
- use_tls: true

Notes:
- Legacy host/port keys are still accepted on load
- Last nickname is remembered
- Password is never stored
- Invalid JSON falls back to defaults with a warning,
  and the broken file is left untouched until you
  save in Settings

### Server config.json
- listen list holds IP/port listeners
- host / port / ports stay synchronized with General Settings
- Existing config keys are preserved across versions
- Custom description/MOTD text is preserved

---

## 8. PUTTING IT ON A WEBSITE

1. Run the server somewhere public, online 24/7:
   a small VPS, or your PC left on with port forwarding.
2. Point a domain at it, e.g. chat.newagepimping.com.
3. Open ports:
   - 6667 for chat clients
   - 8080 for web chat
   Or put web chat behind HTTPS with a reverse proxy.
4. Embed the web chat with an iframe, or link to it.
5. Desktop users point config.json server_ip/server_port
   at your public server.

Python note: desktop Python/Tkinter does not run natively
in a browser. The web chat is JavaScript in the browser
talking to the Python server, which is the normal way
websites work.

---

## 9. SECURITY CHECKLIST

Before going public:
- [ ] Change all placeholder/default passwords
- [ ] Turn on TLS
- [ ] Set clone limits
- [ ] Set filtering options in the console
- [ ] Use a strong Sysop/Admin password
- [ ] Back up config.json and the database
- [ ] Only open the ports you need

---

## 10. TESTING

Verified test suites:
- Client: 40/40 passed
  Config defaults, missing-file creation, edited
  server_ip/server_port/TLS/default_room, invalid-JSON
  fallback, settings save round-trip, password absent
  from file, guest/registered/staff/Lobby live tests,
  GUI smoke test with title MSN Chat Client — %#Lobby
- Server live-config: 35/35 passed
  Live port change, users staying connected, old port
  refusing, bind-failure rollback, add/remove extra port
- Server main suite: 37/37 passed

Packages:
- msn-chat-ircx-server.zip
- msn-chat-client.zip

---

## 11. NOTES

- MSN is a Microsoft trademark. Fine for private/testing use;
  public release under that name could attract attention.
- Emoticon and hammer artwork is original, drawn in the
  classic style, not copied Microsoft artwork.
- Default room is %#Lobby everywhere: client, web chat,
  config and documentation.
