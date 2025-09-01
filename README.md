<img width="1224" height="677" alt="image" src="https://github.com/user-attachments/assets/f69a9a68-492c-4db1-9592-d9cde039cf2d" />
<img width="1085" height="155" alt="image" src="https://github.com/user-attachments/assets/78c2501c-5d07-4eca-a9f1-8e540dc71afa" />
<img width="830" height="691" alt="image" src="https://github.com/user-attachments/assets/ecb017dc-941a-47a7-81c4-f6e9c3940a7d" />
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
