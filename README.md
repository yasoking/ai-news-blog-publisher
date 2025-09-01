<img width="1234" height="677" alt="Workflow Overview" src="https://github.com/user-attachments/assets/69b9a488-492c-4d01-9932-d9c4e939cf2f" />
<img width="1885" height="135" alt="n8n Interface" src="https://github.com/user-attachments/assets/78c28d1c-5087-4eca-a9f1-8dc348dc71afa" />
<img width="838" height="691" alt="Content Processing" src="https://github.com/user-attachments/assets/cc8d17dc-941a-47a7-83c4-f6efec3948a7" />
News Aggregator & Publisher (n8n Workflow)
This project uses n8n workflows to collect news from various APIs, schedule content, and automatically publish to both a Blogger site and Telegram channel.

Overview
<p1>This n8n-based system automatically:<p1/>

Fetches news from multiple API sources

Processes and formats the content

Schedules publications for optimal timing

Publishes to Blogger/Blogspot

Sends to Telegram channel via bot

Prerequisites
n8n instance (self-hosted or cloud)

Telegram Bot Token (from @BotFather)

Blogger API access

News API keys from your preferred sources

Installation
Set up n8n (if not already installed):

bash
npm install n8n -g
n8n start
Import the workflow:

Open your n8n interface

Go to Workflows → Import from File

Select the provided JSON workflow file

Configure credentials:

Telegram Bot Token

Blogger OAuth credentials

News API keys

Schedule preferences

Workflow Configuration
1. News Collection Nodes
Configure HTTP Request nodes for each news source

Set up API keys and parameters for each source

Adjust parsing as needed for different response formats

2. Content Processing
Use Function nodes to format content consistently

Set up filters to remove duplicates or irrelevant content

Add metadata for scheduling and categorization

3. Scheduling
Configure Schedule trigger nodes for automated execution

Set appropriate intervals (e.g., hourly, daily)

Add conditional logic for different time zones

4. Publisher Nodes
Blogger Integration:

Set up OAuth connection to Google Blogger

Configure blog ID and publishing options

Telegram Integration:

Add Telegram bot token

Set channel username (@yourchannel)

Configure message formatting

Usage
Manual trigger: Execute the workflow manually to test

Automated operation: The workflow will run automatically based on your schedule settings

Monitoring: Check the workflow history for any errors or issues

Customization
Add new news sources by duplicating and modifying HTTP Request nodes

Adjust content formatting in the Function nodes

Modify publishing schedule in the Schedule trigger nodes

Add additional publishing platforms as needed
