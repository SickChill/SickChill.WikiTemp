# **How to use Jackett with SickChill**

SickChill includes a built-in **Jackett-SC** torrent provider.

> **Important (Migrating from older guides):** Do **not** add Jackett as a Custom Newznab provider. If you previously added a Custom Newznab provider named `Jackett`, delete or disable it under **Settings -> Search Providers -> Configure Custom Newznab Providers** and use **Jackett-SC** instead. **NZB Search does not need to be enabled** for Jackett-SC.

## Part 1: Set up Jackett

1. Go to [https://github.com/Jackett/Jackett](https://github.com/Jackett/Jackett) and follow the installation instructions for your OS.
   - Install Jackett as a service so it starts automatically.
   - Once running, open the Jackett Dashboard in your browser (default: `http://127.0.0.1:9117/UI/Dashboard`).
2. Add your trackers by clicking **Add Indexer** near the top.  
   ![Jacket01](images/Jacket01.png)  
   **Note:** When starting out, filtering by **public** and your preferred language is an easy way to test.
3. Click the **wrench** icon on a tracker to configure its details and categories, then click **Okay**.  
   ![Jacket02](images/Jacket02.png)

   ![Jacket03](images/Jacket03.png)  
   **Note:** Semi-private and private trackers require additional details (cookies, credentials, or site API keys).

4. Click **Test** on your configured indexer(s) and confirm a green check appears.  
   ![Jacket04](images/Jacket04.png)
5. Copy the **API Key** shown in the upper-right corner of the Jackett Dashboard.  
   ![Jacket06](images/Jacket06.png)

## Part 2: Configure Jackett-SC in SickChill

6. Make sure your torrent download client (qBittorrent, Transmission, Deluge, etc.) is configured and **Search torrents** is enabled under **Settings (gearwheels) -> Search Settings -> Torrent Search**, then click **Save Changes**.  
   (See [Settings-explained](Settings-explained#torrent-search) if you have not configured a torrent client yet.)
7. Go to **Settings -> Search Providers -> Provider Priorities**.
8. Check **Jackett-SC** in the list and drag it to your preferred priority position, then click **Save Changes**.  
   ![provider-priorities](images/provider-priorities-torrent.png)
9. Switch to the **Provider Options** tab and select **Jackett-SC** from the **Configure provider** drop-down.  
   ![Jackett-SC options](images/JackettSC-options.png)
10. Fill in the Jackett-SC settings:
    - **Site URL:** Your Jackett base URL (default: `http://127.0.0.1:9117`), or paste a full Torznab feed URL.
    - **Jackett indexer:** Leave as `all` to search every configured Jackett indexer, or enter a single Jackett indexer id.
    - **Api key:** Paste the API key copied from the Jackett Dashboard.
    - **Jackett search categories:** Click **Fetch Categories**, select the TV categories you want on the left (e.g., `5000`, `5030`, `5040`, `5045`, `5050`, `5060`, `5070`), then click **Update Categories**.
    - Check **Enable daily searches** and **Enable backlog searches** (and adjust seed ratio / minimum seeders if desired).
11. Click **Save Changes**.

## Part 3: Verify it works

12. Manually search for an episode in SickChill, then check **Tools -> View Log** to confirm `[Jackett-SC]` is performing searches.
13. You can also click **View Logs** in the Jackett Dashboard to inspect incoming requests from SickChill.  
    ![Jacket22](images/Jacket22.png)

If you run into trouble, ask for help on the [SickChill Discord](https://discord.gg/U8WPBdf).
