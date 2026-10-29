# Notifications and Widget (Android)

## Notifications when the app is closed
With **Household sync** on, the Android app checks for household news about every 15 minutes in the background and shows notifications for:

- 🚗 **Store runs**: "Poppy is going to Hannaford tomorrow — get your list in before 12 PM", plus a **"list closes soon"** reminder about an hour before the cutoff
- 🛒 **Someone is at the store**: "Poppy is at Hannaford"
- 📝 **New list requests**: "Andrew requested Coffee"
- 🪫 **Used the last of something**

Choose which ones you want in **Settings › Notifications**. Android 13+ asks for permission the first time; you can also tap **Allow notifications on this phone**. You don't get notified about your own actions.

*How it works:* phones post short notices to the household's private notice list in Supabase (kept 14 days). There is no Firebase. Android may delay background checks a little when the battery is low.

## Home-screen widget
Long-press the home screen › **Widgets** › **Shelf & Stock list**. It shows:

- your shopping list (first 7 items),
- the next store run,
- **Use it or lose it**: what's about to go bad.

It updates whenever you use the app, and every ~15 minutes from the shared kitchen when the app is closed. Tap it to open the app.

## Icon style
**Settings › Icon style**: **3D** uses Microsoft's Fluent Emoji 3D icons (bundled with the app, so they work offline and look the same on every phone); **Phone** uses your phone's own emoji.
