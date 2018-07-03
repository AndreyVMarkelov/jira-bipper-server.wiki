## Multi-Channel Notifications sender with Infobip for Jira.

### [Installation and upgrade:](#installation)

Installing _Beeper – Multi-Channel Notifications_ is a standard procedure and is done via Universal Plugin Manager (UPM). For more information about UPM, refer to [Atlassian documentation](https://confluence.atlassian.com/upm/about-the-universal-plugin-manager-305759439.html).

```
To install add-ons you must have Admin permissions in Jira.
```

#### Installing directly from Atlassian Marketplace

If you are connected to the Atlassian Marketplace website from your Jira administration console, you can install _Beeper – Multi-Channel Notifications_ directly from the Marketplace. For more information, see [Atlassian documentation on installing add-ons](https://confluence.atlassian.com/upm/installing-add-ons-273875715.html#Installingadd-ons-Installingadd-onsdirectlyfromAtlassianMarketplace).

1. Log into your Jira as Admin.
2. In the cog wheel menu, go to Add-ons.
3. In the search field of the Find new add-ons section, search for _Beeper – Multi-Channel Notifications_ for Jira app.

This installation method is the quickest way. You can also install by file upload, as described in the next section.

#### Installing by file upload

1. Download the _Beeper – Multi-Channel Notifications_ file from the Atlassian Marketplace.
2. Log into your Jira as Admin.
3. From Jira administration console, click the Manage add-ons link.
4. Click Upload add-on and select the file you downloaded, and click Upload.

### [Setup Infobip Account:](#account)

To be able sending multi-channel messages you have to had Infobip account.

1. To setup Infobip account details go to Jira Administration > Add-ons > _Beeper Configuration_ > _Beeper Settings_. Click _Beeper Settings_.

<center><img src="admin.png"/></center>

2.1 Click _Setup API Key_ if you already have generated account key. Then enter sender name, account key and click _Save_.

<center><img src="setupKey.png"/></center>


2.2 Click _Generate Infobip API Key_ if you want to generate new API key for the plugin. Then enter sender name, account key, username, password and click _Save_.

<center><img src="generateKey.png"/></center>

### [Contacts:](#contacts)

To be able send to Jira users messages you need to setup phone numbers.

It is possible to do with 2 ways:

1. Go to Jira Administration > Add-ons > _Beeper Configuration_ > _Beeper Contacts_. Click _Beeper Contacts_.

<center><img src="contacts.png"/></center>

Then put username and phone numbers.

2. Go to user profile.

<center><img src="profile.png"/></center>

Then setup phone number.

### [Send Message Post Function:](#postfunction)

1. Go to workflow Post Functions and select _Send Infobip Message_.
<center><img src="pf-select.png"/></center>

2. Setup message text and choose appropriate destination.

<center><img src="pf-edit.png"/></center>

Substitution variables:
```
{{issue_key}}
{{issue_link}}
{{issue_type}}
{{issue_summary}}
{{issue_description}}
{{issue_status}}
{{issue_priority}}
{{issue_project_key}}
{{issue_project_name}}
{{issue_resolution}}
{{issue_assignee_id}}
{{issue_reporter_id}}
{{issue_creator_id}}
{{issue_assignee_name}}
{{issue_reporter_name}}
{{issue_creator_name}}
```

### [Examples:](#examples)

1. SMS Message
<center><img src="smsview.png"/></center>
