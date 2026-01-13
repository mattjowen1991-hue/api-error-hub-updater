# API Support Hub Updater

A browser-based utility that compares live Hubstaff API error codes against your API Support Hub and generates step-by-step update instructions.

## 🎯 What It Does

This tool automates the process of keeping your API Support Hub synchronized with Hubstaff's live API error codes by:

1. **Fetching live error codes** - Copy the response directly from the Developer Portal
2. **Parsing your hub** - Extracts the `errorCodes` array and `supportGuidance` object from your HTML file
3. **Comparing both sources** - Identifies new errors, updated messages, and removed errors
4. **Generating instructions** - Provides copy-paste code blocks for each required change

---

## 🚀 Quick Start

### Step 1: Get Live Error Codes from Developer Portal

1. Open the [Hubstaff Developer Portal](https://developer.hubstaff.com/docs/hubstaff_v2#tag/errors)
2. Find the `/v2/error_codes` endpoint
3. Click **Authorize** and complete the OAuth2 flow
4. Click **Send** to make the request
5. Copy the entire JSON response from the **Body** section

### Step 2: Open the Updater

Open `hubstaff-api-support-hub-updater.html` in any browser.

### Step 3: Paste & Load

1. **Paste the API response** into the Step 1 text area
   - You'll see a confirmation like "✅ Parsed 47 error codes from API"
2. **Load your API Support Hub** by either:
   - Dragging `hubstaff-api-support-hub.html` into the drop zone, OR
   - Clicking "Or paste your HTML code directly" and pasting the code

### Step 4: Compare & Update

1. Click **"Compare & Find Changes"**
2. Review the results summary
3. Follow each numbered instruction to update your hub
4. Use the **📋 Copy** buttons to grab code snippets

---

## 📊 What It Detects

### New Errors 🆕

Error codes that exist in the live API but are missing from your hub.

**Example output:**
```
New Error: 14406
activity_break_required
Category: Time/Activity

ADD this line after error 14405:
{"code":14406,"key":"activity_break_required","message":"A break is required before continuing."},
```

### Message Updates 📝

Errors where the code exists but the message text has changed.

**Example output:**
```
Message Update: 13000
rate_limit_exceeded

FIND:
"message":"Rate limit exceeded."

REPLACE WITH:
"message":"Rate limit has been reached. Please wait before making your next request."
```

### Removed Errors ℹ️

Errors that exist in your hub but are no longer in the live API. These are shown for informational purposes - you may want to keep them for backwards compatibility.

---

## 📁 File Parsing

### What It Extracts from Your Hub

| Data | Location | Purpose |
|------|----------|---------|
| Error codes | `const errorCodes = [...]` | Array of all error objects |
| Guidance codes | `const supportGuidance = {...}` | Which errors have troubleshooting guidance |

### Expected JSON Format

The API returns error codes in this format:
```json
{
  "error_codes": [
    {
      "code": 10001,
      "key": "auth_not_authorized",
      "message": "You do not have the access rights required to do this action."
    },
    ...
  ]
}
```

The tool also accepts a direct array format (without the `error_codes` wrapper).

---

## 📈 Results Summary

After comparison, you'll see statistics for:

| Stat | Description |
|------|-------------|
| **Live API Errors** | Total error codes in the live API |
| **In Your Hub** | Total error codes currently in your hub |
| **New Errors** | Errors to add to your hub |
| **Message Updates** | Errors with changed message text |

---

## 🔧 How It Works

### 1. JSON Parsing

The tool accepts the API response and extracts the error codes array:
```javascript
liveErrorCodes = data.error_codes || data;
```

### 2. HTML Parsing

Your API Support Hub HTML is parsed using regex to extract:
```javascript
// Extract errorCodes array
const errorCodesMatch = html.match(/const\s+errorCodes\s*=\s*\[([\s\S]*?)\];/);

// Extract supportGuidance keys
const guidanceMatch = html.match(/const\s+supportGuidance\s*=\s*\{([\s\S]*?)\n\s{8}\};/);
```

### 3. Comparison Logic
```javascript
// Find new errors (in live but not in hub)
for (const liveError of liveErrorCodes) {
    if (!toolCodeSet.has(liveError.code)) {
        newErrors.push(liveError);
    }
}

// Find updated messages (same code, different message)
if (toolError.message !== liveError.message) {
    updatedErrors.push({...});
}

// Find removed errors (in hub but not in live)
const removedErrors = toolErrorCodes.filter(e => !liveCodeSet.has(e.code));
```

### 4. Smart Insertion Hints

For new errors, the tool suggests where to insert them based on error category:
```javascript
// Find the last error in the same category
const sameCategory = toolErrorCodes
    .filter(e => getCategory(e.code) === category)
    .sort((a, b) => a.code - b.code);

const insertAfter = sameCategory[sameCategory.length - 1];
```

---

## 🏷️ Error Categories

Errors are categorized by their code range:

| Category | Code Range | Color |
|----------|------------|-------|
| Authentication | 10000-10999 | 🔴 Red |
| Validation | 11000-11999 | 🟡 Yellow |
| Resource | 12000-12999 | 🔵 Blue |
| Rate Limit | 13000-13999 | 🟣 Purple |
| Time/Activity | 14000-14999 | 🟠 Orange |
| System | 15000-15999 | ⚪ Gray |

---

## 💡 Tips

### Keyboard Shortcuts

Use **⌘ + F** (Mac) or **Ctrl + F** (Windows) to quickly find code in your HTML file.

### Copy Buttons

Each code block has a **📋 Copy** button that copies the exact text you need. The button shows **✅ Copied!** for 2 seconds after clicking.

### Maintaining Order

When adding new errors, insert them in numerical order within their category. The tool suggests the best insertion point.

### Don't Forget Commas

When adding new error codes, remember to add a comma after the previous entry:
```javascript
{"code":14405,"key":"activity_existing_screen","message":"..."},  // Add comma here
{"code":14406,"key":"activity_new_error","message":"..."}         // New entry
```

### Don't Forget Guidance

After adding new error codes, consider whether they need support guidance. Add entries to the `supportGuidance` object for errors you expect to encounter frequently:

```javascript
const supportGuidance = {
    // ... existing entries ...
    
    14406: {
        title: "Break Required",
        guidance: "The user needs to take a break before continuing to track time.",
        steps: [
            "Check the organization's work break policy settings",
            "Verify the user has taken required breaks"
        ],
        template: "Your organization requires breaks during work sessions. Please take the required break before continuing to track time."
    }
};
```

---

## 🔄 Recommended Update Workflow

1. **Monthly check** - Run the comparison once a month to catch new errors
2. **After API updates** - Check after Hubstaff announces API changes
3. **Before releases** - Verify your hub is current before sharing with the team

---

## 📋 Example Session

**Input:**
- Live API: 48 error codes
- Your hub: 47 error codes

**Output:**
```
Results:
✅ Live API Errors: 48
✅ In Your Hub: 47
🆕 New Errors: 1
📝 Message Updates: 0

Change 1: New Error 14406
Category: Time/Activity
Key: activity_break_required

ADD this line after error 14405:
{"code":14406,"key":"activity_break_required","message":"A break is required."},
```

---

## 🛠️ Technical Details

### Browser Compatibility

Works in all modern browsers:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

### No Server Required

The tool runs entirely in the browser. No data is sent to any server - all parsing and comparison happens locally.

### File Size Limits

- JSON response: No practical limit
- HTML file: No practical limit (parsed in memory)

---

## 📁 Related Files

| File | Purpose |
|------|---------|
| `hubstaff-api-support-hub.html` | Main support tool for diagnosing customer API errors |
| `hubstaff-api-support-hub-updater.html` | This tool - keeps the hub synchronized |
| `README.md` | Documentation for the API Support Hub |
| `README-updater.md` | This documentation |

---

## 🆘 Troubleshooting

### "Invalid JSON" Error When Pasting

- Ensure you copied the complete JSON response (should start with `{` and end with `}`)
- Check that the API request returned a 200 OK response
- Make sure you're copying from the Body section, not the Headers

### "Could not parse the HTML file" Error

- Ensure you're using the complete HTML file
- Check that `const errorCodes = [...]` exists in the file
- Try using the paste option instead of file upload

### OAuth2 Authorization Issues in Portal

- Make sure you've selected the required scopes before authorizing
- Try clicking "Clear" and re-authorizing if the token expired
- If PATs aren't working, use the portal's built-in OAuth2 flow instead

### No Changes Detected

If no changes are found, your hub is already up to date! The comparison is exact, so even whitespace differences in messages will be detected.

---

## 📝 Version History

| Version | Changes |
|---------|---------|
| v2.0 | Rebranded to "API Support Hub Updater", updated styling to match main hub, improved user guide |
| v1.1 | Simplified workflow - paste JSON directly from Developer Portal instead of curl/terminal |
| v1.0 | Initial release with curl-based workflow |

---

## 📄 License

Internal tool for Hubstaff support team use.
