# Tutorial: Enable Game Images in the Bot

> **Goal:** Display OGame item images in the bot interface (Brain module and others).

---

## Steps

### 1. Access Admin Settings

Go to your bot's admin settings page:

```
https://{YourTunnel}.me.ogame.ninja/admin/settings
```

Or for self-hosted users:

```
http://127.0.0.1:8080/admin/settings
```

### 2. Configure the Images URL

Find the **Images URL** field and set it to:

```
https://gf3.geo.gfsrv.net/cdn53/7a9861be0c38bf7de05a57c56d73cf.jpg
```

### 3. Save and Refresh

1. Click **Save**
2. Press `F5` to refresh the page

Images will now appear on the following pages:

- **Brain**
- **Conqueror**
- **Empire** (`empire/{celestial}`)
- **Flights**
- **Expeditions**
