# make-ai-study-assistant
# AI Study Assistant (Make + Google Sheets + Gemini AI)

An automated study workflow built in Make that turns a list of Python topics into beginner-friendly study guides.

## How It Works
1. **Trigger (Google Sheets):** Watches for new study topics added to Column A (`study topic`).
2. **AI Processing (Gemini 2.5 Flash):** Sends each topic to Gemini AI acting as a Python teacher to generate definitions, syntax, and two real-world beginner examples.
3. **Update (Google Sheets):** Writes the generated explanation back into Column B (`ai explanation`) of the same row.
<img width="1263" height="590" alt="image" src="https://github.com/user-attachments/assets/de83ee51-b53d-43b6-b9c9-3d5208ceead5" />



## How to Use This Blueprint
1. Download the `.json` blueprint file from this repository.
2. Open Make, create a new scenario, click **More (`...`)** > **Import Blueprint**, and upload the file.
3. Connect your own Google Sheets and Gemini AI accounts.
