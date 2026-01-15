# RSS RAG Ingester OWUI (Function - Filter)

A comprehensive Open WebUI Filter/Inlet function for automatically injecting RSS news feeds into chat conversations. This function detects news-related queries and injects real-time RSS feed data into the conversation context, providing up-to-date news information to the LLM.

---

## Table of Contents

1. [Installation](#installation)
   - [Option 1: Open WebUI Function (Python) - Recommended](#option-1-open-webui-function-python---recommended)
   - [Option 2: Standalone Go Application](#option-2-standalone-go-application)
2. [Quick Start](#quick-start)
3. [Usage Guide](#usage-guide)
4. [Quick Reference](#quick-reference)
5. [Troubleshooting](#troubleshooting)
6. [Dependencies](#dependencies)

---

## Installation

You have **two options** for using RSS RAG ingest with Open WebUI:

1. **Open WebUI Function (Python)** - Installs directly within Open WebUI as a Function (Recommended)
2. **Standalone Go Application** - Runs as a separate process

---

### Option 1: Open WebUI Function (Python) - Recommended

This option installs RSS RAG ingest directly as a Function within Open WebUI, making it easier to manage and use.

#### Advantages

- ✅ No separate process to manage
- ✅ Integrated into Open WebUI interface
- ✅ Can be triggered from chat or as an action button
- ✅ Easier configuration through Open WebUI settings
- ✅ No need to build Go application

#### Prerequisites

1. **Python packages** (installed automatically by Open WebUI):
   - `feedparser` - RSS feed parsing
   - `requests` - HTTP requests
   - `html2text` - HTML to markdown conversion
   - `pydantic` - Data validation

2. **Open WebUI** with Functions enabled

#### Step-by-Step Installation

##### Step 1: Install Required Python Packages

**IMPORTANT**: The function includes dependency metadata, but you may need to install packages manually.

**Option A: Automatic (when saving function)**
- The function metadata includes `requirements: feedparser>=6.0.10,requests>=2.31.0,html2text>=2024.2.26,pydantic>=2.0.0`
- Open WebUI should auto-install when you save the function
- If you see "no module feedparser" errors, use Option B

**Option B: Manual Installation**

Install in Open WebUI's Python environment:

```bash
# Docker installation
docker exec -it <open-webui-container> pip install feedparser requests html2text pydantic

# pip/uv installation
pip install feedparser requests html2text pydantic

# Or in Open WebUI's terminal/shell
pip install feedparser requests html2text pydantic
```

**See [Dependencies](#dependencies) section for detailed instructions based on your installation method.**

##### Step 2: Open Open WebUI Functions

1. Navigate to your Open WebUI instance
2. Go to **Workspace** → **Functions** (or **Admin Settings** → **Functions**)
3. Click **"+"** or **"Add New Function"**

##### Step 3: Configure the Function

- **Name**: `RSS RAG Ingest`
- **Description**: `Fetch RSS feeds and upload articles to Knowledge Base`
- **Type**: Select **Action Function**

##### Step 4: Paste the Code

1. Open `openwebui_rss_function.py` from this directory
2. Copy the entire file contents
3. Paste into the function code editor in Open WebUI

##### Step 5: Configure Valves (Settings)

In the function editor, you can configure default values:

- **feed_url**: Leave empty (will be provided when calling)
- **feed_id**: Leave empty (will be provided when calling)
- **feed_name**: Leave empty (will be provided when calling)
- **knowledge_base_id**: Enter your default Knowledge Base UUID
- **openwebui_url**: `http://localhost:8080` (adjust if different)
- **openwebui_api_key**: Your API key (if required)
- **follow_links**: `true` (fetch full article content)
- **html_to_markdown**: `true`

##### Step 6: Save and Enable

1. Click **Save**
2. Toggle the function to **Enabled**
3. Go to **Workspace** → **Models**
4. Select your model(s)
5. Assign the "RSS RAG Ingest" function

---

### Option 2: Standalone Go Application

This is the original Go implementation that runs as a separate process.

#### Prerequisites

1. **Go Programming Language** (1.19 or later)
   - Download from: https://go.dev/dl/
   - Verify installation: `go version`

2. **C Build Environment** (required for SQLite driver)
   - **Windows**: Install [TDM-GCC](https://jmeubank.github.io/tdm-gcc/) or [MinGW-w64](https://www.mingw-w64.org/)
   - **Linux**: `sudo apt-get install build-essential` (Debian/Ubuntu) or equivalent
   - **macOS**: Install Xcode Command Line Tools: `xcode-select --install`

3. **Open WebUI** (already installed and running)
   - Ensure you have API access enabled
   - You'll need your API endpoint and token

#### Installation Steps

##### Step 1: Clone the Repository

```powershell
cd C:\Users\p.sutevski\Desktop\Automations
# Note: This is a Python function for Open WebUI, not a standalone Go application
# The Go standalone version is no longer part of this repository
```

##### Step 2: Build the Application

```powershell
go build -o rss-rag-ingest.exe
```

**Note**: If you encounter CGO errors, ensure your C build environment is properly installed and accessible in your PATH.

##### Step 3: Configure the Tool

1. Copy the example configuration:
   ```powershell
   Copy-Item config-example.yml config.yml
   ```

2. Edit `config.yml` with your settings:

```yaml
db_file: ./db.sqlite3
content_dir: ./items
open-webui:
  api_endpoint: http://localhost:8080/api/v1  # Your Open WebUI API endpoint
  api_token: YOUR_OPENWEBUI_API_TOKEN         # Your API token
rss:
  - id: example_feed
    name: Example RSS Feed
    url: https://example.com/feed.xml
    data_in_link: true
    html_to_markdown: true
    owui_knowledge_base: YOUR_KNOWLEDGE_BASE_UUID
```

##### Step 4: Get Your Open WebUI API Token

1. Open your Open WebUI instance in a browser
2. Go to **Settings** → **API Keys**
3. Create a new API key or copy an existing one
4. The API endpoint is typically: `http://localhost:8080/api/v1` (adjust port if different)

##### Step 5: Get Your Knowledge Base ID

1. In Open WebUI, go to **Knowledge Base** section
2. Create a new Knowledge Base or select an existing one
3. The Knowledge Base ID is the UUID in the URL when viewing the knowledge base
   - Example URL: `http://localhost:8080/kb/123e4567-e89b-12d3-a456-426614174000`
   - The ID is: `123e4567-e89b-12d3-a456-426614174000`

##### Step 6: Configure RSS Feeds

Edit the `rss` section in `config.yml`:

- **`id`**: Unique identifier (lowercase, no spaces) - **DO NOT CHANGE** after initial setup
- **`name`**: Display name for the feed (no special characters)
- **`url`**: Direct URL to the RSS feed
- **`data_in_link`**: 
  - `true`: Follow links in RSS entries to get full article content
  - `false`: Use RSS entry metadata only (good for microblogs)
- **`html_to_markdown`**: Convert HTML to markdown (recommended: `true`)
- **`author_override`** (optional): Override author name if RSS doesn't provide one
- **`owui_knowledge_base`**: Your Knowledge Base UUID

##### Step 7: Run the Tool

```powershell
.\rss-rag-ingest.exe
```

The tool will:
1. Check RSS feeds for new items
2. Process articles (following links if `data_in_link: true`)
3. Convert to markdown
4. Upload to your Open WebUI Knowledge Base
5. Track processed items in `db.sqlite3` to avoid duplicates

#### Configuration Example

Here's a complete example configuration:

```yaml
db_file: ./db.sqlite3
content_dir: ./items
open-webui:
  api_endpoint: http://localhost:8080/api/v1
  api_token: sk-1234567890abcdef
rss:
  - id: hackernews
    name: Hacker News
    url: https://hnrss.org/frontpage
    data_in_link: true
    html_to_markdown: true
    owui_knowledge_base: 123e4567-e89b-12d3-a456-426614174000
  - id: techcrunch
    name: TechCrunch
    url: https://techcrunch.com/feed/
    data_in_link: true
    html_to_markdown: true
    owui_knowledge_base: 123e4567-e89b-12d3-a456-426614174000
```

#### Automation (Optional)

To run automatically, you can:

1. **Windows Task Scheduler**: Create a scheduled task to run the tool periodically
2. **Cron Job** (Linux/macOS): Add to crontab
3. **PowerShell Script**: Create a script that runs the tool and schedule it

Example PowerShell script (`run-rss-ingest.ps1`):

```powershell
cd C:\Users\p.sutevski\Desktop\Automations\rss-rag-ingest
.\rss-rag-ingest.exe
```

---

## Quick Start

### 1. Get Your Knowledge Base ID

- Open Knowledge Base in Open WebUI
- Copy UUID from URL: `/kb/YOUR_UUID_HERE`

### 2. Use the Function

Type in any chat:
```
ingest_rss <feed_url> <feed_id> <feed_name> [knowledge_base_id]
```

---

## Usage Guide

### Prerequisites

- ✅ Function is installed in Open WebUI (see [Installation](#installation))
- ✅ Dependencies are installed (see [Dependencies](#dependencies) if needed)
- ✅ Function is enabled in Open WebUI
- ✅ You have a Knowledge Base created in Open WebUI

### Step 1: Get Your Knowledge Base ID

Before using the function, you need your Knowledge Base UUID:

1. Open Open WebUI in your browser
2. Navigate to **Knowledge Base** (usually in the sidebar or Workspace menu)
3. Create a new Knowledge Base or select an existing one
4. When viewing the Knowledge Base, look at the URL:
   ```
   http://localhost:8080/kb/123e4567-e89b-12d3-a456-426614174000
   ```
5. Copy the UUID part (the long string after `/kb/`)
   - Example: `123e4567-e89b-12d3-a456-426614174000`

### Step 2: Using the Function

#### Method 1: Via Chat Message (Recommended)

1. **Open a chat** in Open WebUI
2. **Type the command** in this format:
   ```
   ingest_rss <feed_url> <feed_id> <feed_name> [knowledge_base_id]
   ```

3. **Example usage:**
   ```
   ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" 123e4567-e89b-12d3-a456-426614174000
   ```

   Or if you set a default Knowledge Base ID in the function valves:
   ```
   ingest_rss https://techcrunch.com/feed/ techcrunch TechCrunch
   ```

#### Method 2: Via Action Button (If Configured)

If you configured the function as an **Action Function**:

1. In any chat message, look for the **"RSS RAG Ingest"** button
2. Click the button
3. The function will prompt you for RSS feed details, OR you can type the command directly in chat

**Note:** If the button doesn't work, use Method 1 (chat message) instead. See [Troubleshooting](#troubleshooting) section for button issues.

**Recommended:** Use Method 1 (chat message) as it's more reliable and provides better feedback.

### Command Format Explained

```
ingest_rss <feed_url> <feed_id> <feed_name> [knowledge_base_id]
```

#### Parameters:

- **`feed_url`** (required): The RSS feed URL
  - Example: `https://techcrunch.com/feed/`
  - Example: `https://hnrss.org/frontpage`

- **`feed_id`** (required): Unique identifier for the feed
  - Use lowercase, no spaces
  - Example: `techcrunch`, `hackernews`, `cbc_politics`
  - ⚠️ **Important**: Don't change this after first use, or items will be re-processed

- **`feed_name`** (required): Display name for the feed
  - Can include spaces and special characters
  - Example: `"TechCrunch"`, `"Hacker News"`, `"CBC News Politics"`

- **`knowledge_base_id`** (optional): Your Knowledge Base UUID
  - Only needed if you didn't set a default in function valves
  - Example: `123e4567-e89b-12d3-a456-426614174000`

### Real-World Examples

#### Example 1: Hacker News
```
ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" 123e4567-e89b-12d3-a456-426614174000
```

#### Example 2: TechCrunch
```
ingest_rss https://techcrunch.com/feed/ techcrunch TechCrunch 123e4567-e89b-12d3-a456-426614174000
```

#### Example 3: CBC News Politics
```
ingest_rss https://www.cbc.ca/webfeed/rss/rss-politics cbc_politics "CBC News Politics" 123e4567-e89b-12d3-a456-426614174000
```

#### Example 4: Multiple Feeds (Run Separately)
```
# First feed
ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" 123e4567-e89b-12d3-a456-426614174000

# Second feed (same knowledge base)
ingest_rss https://techcrunch.com/feed/ techcrunch TechCrunch 123e4567-e89b-12d3-a456-426614174000
```

### What Happens When You Run It

1. **Fetches RSS Feed**: Downloads and parses the RSS feed
2. **Checks for New Items**: Compares against previously processed items
3. **Fetches Article Content**: Follows links to get full article content (if enabled)
4. **Converts to Markdown**: Converts HTML content to readable markdown
5. **Uploads to Knowledge Base**: Uploads each new article to your specified Knowledge Base
6. **Tracks Processed Items**: Saves processed items to avoid duplicates

### Understanding the Response

After running the function, you'll see a response like:

```
✅ RSS Feed Processing Complete

**Feed:** Hacker News
**Processed:** 5 items
**Skipped:** 12 items

**Errors:** 0
```

- **Processed**: New articles uploaded to Knowledge Base
- **Skipped**: Articles already processed (duplicates avoided)
- **Errors**: Any issues encountered (if any)

### Tips for Best Results

#### 1. Use Consistent Feed IDs
- Once you use a `feed_id`, keep using the same one
- Changing the `feed_id` will cause items to be re-processed

#### 2. Set Default Knowledge Base
- Configure the Knowledge Base ID in function valves to avoid typing it each time
- Go to Functions → Edit → Set `knowledge_base_id` valve

#### 3. Monitor Processing
- Check the response for errors
- Review your Knowledge Base to see uploaded articles

#### 4. Run Regularly
- Set up a schedule to run the function periodically
- Or run manually when you want fresh content

#### 5. Choose Good Feed IDs
- Use descriptive, lowercase IDs
- Examples: `hackernews`, `techcrunch`, `cbc_politics`
- Avoid special characters and spaces

### Advanced Usage

#### Setting Default Values

Edit the function valves to set defaults:

1. Go to **Workspace** → **Functions**
2. Click on **RSS RAG Ingest** function
3. Edit the **Valves** section:
   - `knowledge_base_id`: Your default KB UUID
   - `openwebui_url`: Your Open WebUI URL (if different)
   - `follow_links`: `true` (fetch full articles)
   - `html_to_markdown`: `true` (convert HTML)

#### Running Multiple Feeds

You can process multiple feeds by running the command multiple times:

```
# Process Hacker News
ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" YOUR_KB_ID

# Process TechCrunch
ingest_rss https://techcrunch.com/feed/ techcrunch TechCrunch YOUR_KB_ID

# Process another feed
ingest_rss https://example.com/feed example "Example Feed" YOUR_KB_ID
```

Each feed maintains its own tracking, so no duplicates across feeds.

---

## Quick Reference

### Command Format

```
ingest_rss <feed_url> <feed_id> <feed_name> [knowledge_base_id]
```

| Parameter | Required | Description | Example |
|-----------|----------|-------------|---------|
| `feed_url` | ✅ Yes | RSS feed URL | `https://techcrunch.com/feed/` |
| `feed_id` | ✅ Yes | Unique ID (lowercase, no spaces) | `techcrunch` |
| `feed_name` | ✅ Yes | Display name | `"TechCrunch"` |
| `knowledge_base_id` | ⚠️ Optional | KB UUID (if not set as default) | `123e4567-e89b-12d3-a456-426614174000` |

### Examples

#### Basic Example
```
ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" 123e4567-e89b-12d3-a456-426614174000
```

#### With Default KB (no UUID needed)
```
ingest_rss https://techcrunch.com/feed/ techcrunch TechCrunch
```

#### Multiple Feeds
```
ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" YOUR_KB_ID
ingest_rss https://techcrunch.com/feed/ techcrunch TechCrunch YOUR_KB_ID
```

### Setup Checklist

- [ ] Function installed in Open WebUI
- [ ] Dependencies installed (feedparser, requests, html2text, pydantic)
- [ ] Function enabled
- [ ] Function assigned to your model
- [ ] Knowledge Base created
- [ ] Knowledge Base ID copied

### Understanding Results

```
✅ RSS Feed Processing Complete

**Feed:** Hacker News
**Processed:** 5 items    ← New articles uploaded
**Skipped:** 12 items     ← Already processed (duplicates avoided)
**Errors:** 0             ← Issues encountered
```

### Pro Tips

1. **Use consistent feed IDs** - Don't change `feed_id` after first use
2. **Set default KB** - Configure in function valves to avoid typing UUID each time
3. **Run regularly** - Process feeds periodically for fresh content
4. **Check results** - Review "Processed" vs "Skipped" counts

---

## Troubleshooting

### Action Button Not Working

If clicking the RSS RAG Ingest button doesn't do anything, try these solutions:

#### Quick Fixes

##### 1. Use Chat Message Instead (Recommended)

The easiest way is to **type the command directly in chat** instead of using the button:

```
ingest_rss https://hnrss.org/frontpage hackernews "Hacker News" YOUR_KB_UUID
```

This method is more reliable and doesn't depend on button functionality.

##### 2. Check Function Configuration

1. Go to **Workspace** → **Functions**
2. Open your "RSS RAG Ingest" function
3. Verify:
   - ✅ Function is **Enabled**
   - ✅ Function type is set to **Action Function**
   - ✅ Function is **assigned to your model** (Workspace → Models)

##### 3. Set Default Values in Function Valves

Instead of using the button, configure defaults:

1. Go to **Workspace** → **Functions**
2. Click on **RSS RAG Ingest**
3. In the **Valves** section, set:
   - `knowledge_base_id`: Your KB UUID
   - `feed_url`: Leave empty (or set a default)
   - `feed_id`: Leave empty (or set a default)
   - `feed_name`: Leave empty (or set a default)

4. Save the function
5. Now try clicking the button again

##### 4. Check Browser Console

1. Open browser Developer Tools (F12)
2. Go to **Console** tab
3. Click the RSS RAG Ingest button
4. Look for any JavaScript errors
5. Check for network errors in the **Network** tab

##### 5. Check Open WebUI Logs

Look for errors in Open WebUI logs:
- Docker: `docker logs <container-name>`
- Direct install: Check terminal where Open WebUI is running
- Service: Check service logs

### Common Issues

#### Issue: Button Doesn't Appear

**Solution:**
- Ensure function is enabled
- Check function is assigned to your model
- Try refreshing the page
- Clear browser cache

#### Issue: Button Clicks But Nothing Happens

**Solution:**
- Check browser console for errors
- Verify dependencies are installed
- Try using chat message method instead
- Check Open WebUI logs for Python errors

#### Issue: "Missing Parameters" Error

**Solution:**
- Set default values in function valves
- Or use chat message format:
  ```
  ingest_rss <feed_url> <feed_id> <feed_name> [knowledge_base_id]
  ```

#### Issue: Function Not Found

**Solution:**
- Re-enable the function
- Re-assign to your model
- Restart Open WebUI
- Re-import the function code

#### Issue: "Function not found" or "Function not responding"

- Ensure the function is enabled in Functions settings
- Check that it's assigned to your model (Workspace → Models)
- Verify dependencies are installed (see [Dependencies](#dependencies))

#### Issue: "Knowledge Base ID is required"

- Provide the Knowledge Base UUID as the last parameter
- Or set it in the function valves as default

#### Issue: "No items processed"

- Check if items were already processed (they'll show as "skipped")
- Verify the RSS feed URL is accessible
- Check function logs for errors

#### Issue: "Error processing feed"

- Verify the RSS feed URL is correct and accessible
- Check your internet connection
- Review error messages in the response

#### Issue: Items not appearing in Knowledge Base

- Verify the Knowledge Base ID is correct
- Check you have permissions to upload to that Knowledge Base
- Review function logs for upload errors

### Why Use Chat Instead of Button?

- ✅ More reliable - doesn't depend on button UI
- ✅ Easier to use - just type and send
- ✅ Better error messages - see responses directly
- ✅ Can copy/paste commands
- ✅ Works consistently across Open WebUI versions

### Recommended Workflow

**Best Practice:** Use chat messages instead of buttons:

1. Type command in chat
2. Get immediate feedback
3. See processing results
4. No button dependency issues

The chat method is more reliable and provides better user experience.

### Still Not Working?

1. **Verify Installation:**
   - Check installation steps in [Installation](#installation) section
   - Ensure all dependencies are installed

2. **Check Dependencies:**
   - See [Dependencies](#dependencies) section
   - Verify packages: `feedparser`, `requests`, `html2text`, `pydantic`

3. **Test Function:**
   - Try a simple chat message first
   - Check if function responds at all

4. **Open WebUI Version:**
   - Some versions may have different Action Function behavior
   - Try updating Open WebUI
   - Check Open WebUI documentation for Action Functions

5. **Report Issue:**
   - Note your Open WebUI version
   - Check browser console errors
   - Check Open WebUI logs
   - Describe what happens when clicking button

---

## Dependencies

If you're getting "no module feedparser" or similar errors, here's how to fix it:

### Method 1: Automatic Installation (Recommended)

The function includes a `requirements` field in its metadata. When you save the function in Open WebUI, it should automatically install the packages. However, if this doesn't work, use Method 2.

### Method 2: Manual Installation

You need to install the packages in Open WebUI's Python environment. The method depends on how you installed Open WebUI:

#### If Using Docker

```bash
# Find your Open WebUI container
docker ps | grep open-webui

# Install packages in the container
docker exec -it <container_name> pip install feedparser requests html2text pydantic
```

#### If Using pip/uv Installation

```bash
# Activate the same Python environment Open WebUI uses
# Then install packages
pip install feedparser requests html2text pydantic
```

#### If Using Conda

```bash
# Activate your conda environment
conda activate open-webui

# Install packages
pip install feedparser requests html2text pydantic
```

#### If Using uv Runtime Manager

```bash
# Install packages in the Open WebUI environment
uv pip install feedparser requests html2text pydantic
```

### Method 3: Install via Open WebUI Terminal/Shell

If Open WebUI provides a terminal interface:

1. Go to Open WebUI Admin/Settings
2. Open Terminal/Shell
3. Run:
   ```bash
   pip install feedparser requests html2text pydantic
   ```

### Method 4: Add to Open WebUI Startup

If you're running Open WebUI with Docker, you can add a startup script:

#### Docker Compose Example

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    # ... other config ...
    command: >
      sh -c "
        pip install feedparser requests html2text pydantic &&
        open-webui serve
      "
```

### Quick Fix: "no module feedparser" Error

#### Immediate Solution

The function has been updated with proper dependency metadata. Here's how to fix it:

##### Step 1: Update the Function Code

1. Open Open WebUI → Workspace → Functions
2. Open your "RSS RAG Ingest" function
3. Replace the entire code with the updated version from `openwebui_rss_function.py`
4. **Save the function** - Open WebUI should now auto-install dependencies

##### Step 2: If Auto-Install Doesn't Work

Install packages manually based on your Open WebUI installation:

**If Using Docker:**
```powershell
# Find your container name
docker ps

# Install packages (replace 'open-webui' with your container name)
docker exec -it open-webui pip install feedparser requests html2text pydantic
```

**If Using pip/uv Directly:**
```powershell
# Install in the same Python environment Open WebUI uses
pip install feedparser requests html2text pydantic
```

**If Using Windows Service/Installer:**
```powershell
# Find Open WebUI's Python executable
# Usually in: C:\Users\<user>\AppData\Local\Programs\Python\...
# Or check Open WebUI installation directory

# Then run:
python -m pip install feedparser requests html2text pydantic
```

##### Step 3: Restart Open WebUI

After installing packages, restart Open WebUI:
- Docker: `docker restart <container-name>`
- Service: Restart the Windows service
- Manual: Stop and start Open WebUI

##### Step 4: Verify

1. Go to Functions in Open WebUI
2. Try to save/enable the function again
3. Check for any error messages

### What Changed

The function now includes:
- ✅ Proper dependency metadata: `requirements: feedparser>=6.0.10,requests>=2.31.0,html2text>=2024.2.26,pydantic>=2.0.0`
- ✅ Better error messages if packages are missing
- ✅ Clear import error handling

### Verify Installation

After installing, verify the packages are available:

```python
# In Open WebUI's Python environment
python -c "import feedparser; import requests; from html2text import html2text; from pydantic import BaseModel; print('All packages installed!')"
```

### Troubleshooting Dependencies

#### "Permission Denied" Error

If you get permission errors, you may need to:
- Use `sudo` (Linux/macOS): `sudo pip install ...`
- Run as administrator (Windows)
- Check file permissions on the Python environment

#### "Package Already Installed" but Still Getting Errors

This might mean:
1. Open WebUI is using a different Python environment
2. Multiple Python installations exist
3. Virtual environment isolation

**Solution**: Find Open WebUI's Python executable:
```bash
# Check which Python Open WebUI uses
ps aux | grep open-webui
# Or check the process
which python  # in the Open WebUI environment
```

#### Still Not Working?

1. **Check Open WebUI Logs**: Look for Python import errors
2. **Verify Python Version**: Open WebUI requires Python 3.11+
3. **Check Function Code**: Ensure the requirements metadata is correct
4. **Restart Open WebUI**: After installing packages, restart the service

### Required Packages

- `feedparser>=6.0.10` - RSS feed parsing
- `requests>=2.31.0` - HTTP requests for fetching articles
- `html2text>=2024.2.26` - HTML to markdown conversion
- `pydantic>=2.0.0` - Data validation (usually pre-installed with Open WebUI)

### Alternative: Use Standalone Go Application

If installing Python packages is problematic, consider using the original Go application instead (see [Option 2: Standalone Go Application](#option-2-standalone-go-application) in the Installation section).

---

## Comparison: Standalone vs Function

| Feature | Standalone (Go) | Function (Python) |
|---------|----------------|-------------------|
| Installation | Requires Go + C compiler | Built into Open WebUI |
| Management | Separate process | Integrated UI |
| Configuration | YAML file | Environment variables |
| Automation | External scheduler | Can be triggered from chat |
| Performance | Faster (compiled) | Good (interpreted) |
| Maintenance | Manual updates | Managed by Open WebUI |

**Recommendation**: Use the **Function** option if you want easier management and integration. Use the **Standalone** option if you need maximum performance or want to run it as a scheduled service.

---

## Additional Resources

- Open WebUI Documentation: https://docs.openwebui.com

---

## Notes

- The tool tracks processed items in a SQLite database to prevent duplicate uploads
- Content is stored locally in the `content_dir` before upload (Standalone version)
- The `id` field in RSS config is critical - changing it will cause re-uploads
- HTML to markdown conversion improves readability in the Knowledge Base
- The function stores processed items in `./rss_ingest.db` by default (Function version)
