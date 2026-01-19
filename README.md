========================================
✨ ZF-UI — README.txt (Zero Framework UI)
========================================

ZF-UI is a clean, lightweight, framework-agnostic UI resource for FiveM.
It’s built to keep your server’s UI consistent across all scripts with:
✅ Toast Notifications (Notify)
✅ Confirm Dialogs (Confirm)
✅ Input Forms (Input)

No framework required. Works great on Qbox/QBCore servers too. 🚀

----------------------------------------
📦 Installation
----------------------------------------
1) Drop `zf-ui` into your resources folder:
   resources/[zf]/zf-ui

2) Ensure it in your server.cfg:
   ensure zf-ui

3) Restart the server or start the resource:
   start zf-ui

----------------------------------------
⚙️ Configuration
----------------------------------------
Config file:
shared/config.lua

Example Config:
Config = {}

Config.TestCommand = 'zfuittest'

Config.Theme = {
    accent  = '#8b5cf6',
    bg      = 'rgba(10, 10, 14, 0.70)',
    panel   = 'rgba(18, 18, 26, 0.92)',
    text    = '#f2f2ff',
    muted   = '#a7a7bd',
    success = '#22c55e',
    error   = '#ef4444',
    warning = '#f59e0b',
    info    = '#3b82f6'
}

-- Default toast timing
Config.ToastDuration = 3200

✅ Tip:
- You can quickly check if zf-ui is working by running:
  /zfuittest

----------------------------------------
🧩 Example Resource Using zf-ui (Full Minimal Example)
----------------------------------------

Create a new resource `zf-example`:

----------------------------------------
📄 fxmanifest.lua
----------------------------------------

fx_version 'cerulean'
game 'gta5'
lua54 'yes'

name 'zf-example'
author 'You'
description 'Example showing how to use zf-ui'
version '1.0.0'

dependencies {
  'zf-core',
  'zf-ui'
}

client_scripts {
  'client/main.lua'
}

----------------------------------------
📄 client/main.lua
----------------------------------------

RegisterCommand('zftestnotify', function()
  exports['zf-ui']:Notify({
    title = 'ZF Example',
    message = 'This is a toast from another script.',
    type = 'success'
  })
end)

RegisterCommand('zftestconfirm', function()
  CreateThread(function()
    local ok = exports['zf-ui']:Confirm({
      title = 'Confirm Test',
      message = 'Do you want to run this action?',
      confirmLabel = 'Run',
      cancelLabel = 'Cancel'
    })

    if ok then
      exports['zf-ui']:Notify({ title = 'ZF Example', message = 'Action confirmed!', type = 'success' })
    else
      exports['zf-ui']:Notify({ title = 'ZF Example', message = 'Action cancelled!', type = 'warning' })
    end
  end)
end)

RegisterCommand('zftestinput', function()
  CreateThread(function()
    local res = exports['zf-ui']:Input({
      title = 'Input Test',
      fields = {
        { type = 'input', label = 'Reason', required = true, placeholder = 'Type reason...' },
        { type = 'number', label = 'Amount', required = false, placeholder = 'Optional' }
      }
    })

    if not res then
      exports['zf-ui']:Notify({ title = 'ZF Example', message = 'Input cancelled', type = 'warning' })
      return
    end

    local reason = res[1]
    local amount = tonumber(res[2]) or 0

    exports['zf-ui']:Notify({
      title = 'ZF Example',
      message = ('Saved: %s | Amount: %d'):format(reason, amount),
      type = 'success'
    })
  end)
end)

----------------------------------------
✅ Ensure it
----------------------------------------
Add to server.cfg:

ensure zf-example

(Recommended order)
ensure zf-core
ensure zf-ui
ensure zf-example

----------------------------------------
🎮 Use
----------------------------------------
/zftestnotify
/zftestconfirm
/zftestinput

----------------------------------------
📌 Best Practices
----------------------------------------
✅ Keep all UI calls in client scripts.
⚠️ Use Confirm for anything destructive.
✅ Use Notify for feedback after every action.
🎨 Keep your UI consistent by using zf-ui in every ZF resource instead of mixing UIs.
🔒 Always validate important actions server-side (money/items/permissions).

----------------------------------------
🛠️ Troubleshooting
----------------------------------------

❌ UI doesn’t show
✅ Ensure zf-ui is started:
   ensure zf-ui
✅ Check F8 console for NUI errors.
✅ Confirm ui_page and files exist and paths match.

❌ Confirm/Input hangs or doesn’t return
✅ Make sure you’re using CreateThread(function() ... end) around calls if you’re doing long logic.
✅ Confirm you’re running the latest fixed web/app.js and web/style.css.
✅ Check for NUI focus conflicts from other UI resources.

----------------------------------------
📜 License / Credits
----------------------------------------
ZF UI by your ZF ecosystem. Customize freely for your server branding. ✨
