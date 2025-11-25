# **📄 How to Run ASP.NET Core MVC App on Phone (Local Network)**

---

## **Step 1: Make sure your devices are on the same network**

* Both your PC and your phone must be connected to the same Wi-Fi/router.
* This is required for your phone to access your PC.

---

## **Step 2: Update `launchSettings.json`**

1. Open `Properties/launchSettings.json` in your project.
2. Modify the profile you use to **listen on all network interfaces**:

**Example:**

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "applicationUrl": "http://0.0.0.0:7254",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

### ✅ Key Notes:

* `0.0.0.0` → listens on **all network interfaces**, not just `localhost`.
* Use the **port your app is currently running on** (replace `7254` with your port if different).
* Prefer **HTTP** for mobile testing. HTTPS usually won’t work on phones with dev certificates.

---

## **Step 3: Open the port in Windows Firewall**

1. Open **PowerShell as Administrator**

   * Right-click Start → PowerShell → Run as Administrator
2. Run the command to allow inbound traffic on your app’s port:

```powershell
New-NetFirewallRule -DisplayName "ASP.NET Core Dev" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 7254
```

Replace `7254` with your app’s port.

### Optional:

* **Check the rule**:

```powershell
Get-NetFirewallRule -DisplayName "ASP.NET Core Dev"
```

* **Delete the rule**:

```powershell
Remove-NetFirewallRule -DisplayName "ASP.NET Core Dev"
```

---

## **Step 4: Find your PC’s local IP address**

1. Run in PowerShell:

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object {$_.IPAddress -like "192.*" -or $_.IPAddress -like "10.*"}
```

2. Note the IPv4 address, e.g., `192.168.29.***`

---

## **Step 5: Run the application**

* Run from **Visual Studio** or using CLI:

```bash
dotnet run
```

* Make sure the application starts and listens on the configured HTTP port (`0.0.0.0:7254`).

---

## **Step 6: Access from your phone**

* Open your phone’s browser.
* Enter the URL using your PC IP and the app port:

```
http://<PC-IP>:<Port>
```

**Example:**

```
http://192.168.29.***:7254
```

> Your ASP.NET Core MVC app should load on your phone 🎉

---

## **Troubleshooting Tips**

1. **Cannot connect / timeout**:

   * Make sure PC and phone are on the **same network**
   * Ensure the **firewall rule is active**
   * Ensure the app is running on **HTTP, not HTTPS**

2. **HTTPS not working**:

   * Development certificates are not trusted on mobile devices. Stick to HTTP.

3. **Port already in use**:

   * Stop any other process using the same port or choose a new port in `launchSettings.json`.

---

✅ **That’s it!**
By following these steps, you can quickly run your ASP.NET Core MVC application on any device in your local network without deploying it.
