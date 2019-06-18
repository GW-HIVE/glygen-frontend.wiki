## ggwiki
ggwiki is used to host an instance of mediawiki. It’s an Ubuntu VM.
### 1. List of Extensions Installed
This is a list of installed extensions.  Installation instructions for each can be found below.
* VisualEditor
* LabeledSectionTransclusion
* PagedTiffHandler
* ParserFunctions
* Scribunto
* TemplateStyles
* Gadgets

### 2. Adding a Logo
1. Navigate to the wiki in a web browser. Either glygen.ccrc.uga.edu/wiki/ or 192.168.2.8/wiki/
2. Log in as admin.
3. In the sidebar, click, Upload file.
4. Click Browse, and browse to your desired logo. Mediawiki expects the logo to be 135x135, and will not resize it.
5. Next, in the sidebar, click Upload file again.
6. Click the link for list of uploaded files.
7. Find the uploaded logo in the list and click file link.
8. Make note of the path in the address bar. You’ll need everything after /wiki/
9. Next, LocalSettings.php on the server needs to be edited. SSH onto the wiki server and edit /var/lib/mediawiki/LocalSettings.php (be sure to use sudo). Change the line setting the wgLogo variable. The line starts with $wgLogo = . Change it to be:
`$wgLogo = $wgScriptPath . '/images/7/78/Logo-glygen-blue.svg';`
Replace /images/7/78/Logo-glygen-blue.svg with the path to the uploaded file noted ealier.

### 3. Adding a Favicon
This is done by the ansible role.
1. Copy the favicon to be used to the server. Then put it in the Mediawiki directory: /var/lib/mediawiki/favicon.ico.
2. Add this line to LocalSettings.php
`$wgFavicon = "$wgScriptPath/favicon.ico";`

### 4. Installing Extensions
**4.1 VisualEditor**

The Ansible wiki role will install VisualEditor, but to install it manually continue with these steps. VisualEditor doesn’t have any extension dependencies, but it does have a dependency called Parsoid. Follow the steps below to install Parsoid, and configure it, and also install VisualEditor and configure it.

First Parsoid needs installed. The steps for this come from here: https://www.mediawiki.org/wiki/Parsoid/Setup
1. Install the package dirmngr and apt-transport-https with
`sudo apt-get install dirmngr apt-transport-https`
2. Add the apt-key for Parsoid repo with (the below is one command)
`sudo apt-key advanced --keyserver keys.gnupg.net --recv-keys 90E9F83F22250DD7`
3. Add the Parsoid repo with:
`sudo apt-add-repository "deb https://releases.wikimedia.org/debian jessie-mediawiki main"`
4. Install parsoid with:
`sudo apt-get update`
`sudo apt-get install parsoid`
5. Edit the file /etc/mediawiki/parsoid/config.yaml. Change the uri value to http://localhost/wiki/api.php
6. Start the parsoid service with:
`sudo systemctl enable parsoid`
`sudo systemctl start parsoid`

Next, the VisualEditor Extension can be installed. Steps came from here: https://www.mediawiki.org/wiki/Extension:VisualEditor#Setting_up_VisualEditor

7. Download the visualeditor extension
`wget https://extdist.wmflabs.org/dist/extensions/VisualEditor-REL1_32-e82e120.tar.gz`
NOTE: This link has likely broken since I wrote this guide. A new download link can be found on the Extensions page: https://www.mediawiki.org/wiki/Extension:VisualEditor
8. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf VisualEditor-REL1_32-e82e120.tar.gz -C /var/lib/mediawiki/extensions`
9. Next, lines need to be added to /var/lib/mediawiki/LocalSettings.php:
     ` wfLoadExtension( 'VisualEditor' );`
      `$wgDefaultUserOptions['visualeditor-enable'] = 1;`
      `$wgHiddenPrefs[] = 'visualeditor-enable';`
      `$wgVirtualRestConfig['modules']['parsoid'] = array(
        'url' => 'http://localhost:8142',
        'domain' => 'localhost',
        'prefix' => 'localhost'
      );`
10. Save that file and the VisualEditor extension should be installed.

**4.2 Scribunto**

This is installed by the Ansible role. Scribunto is needed for some of the Infobox Templates imported from Wikipedia. For more info on the infoboxes, look at the Importing Infobox Templates from Wikipedia section. Instructions come from here: https://www.mediawiki.org/wiki/Extension:Scribunto
1. Download the Scribunto extension
`wget https://extdist.wmflabs.org/dist/extensions/Scribunto-REL1_32-0d6a8f6.tar.gz`
This link may change. To find the newest link, go to https://www.mediawiki.org/wiki/Extension:Scribunto
2. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf Scribunto-REL1_32-0d6a8f6.tar.gz -C /var/lib/mediawiki/extensions`
3. Next, lines need to be added to /var/lib/mediawiki/LocalSettings.php:
`wfLoadExtension( 'Scribunto' );`
`$wgScribuntoDefaultEngine = 'luastandalone';`

**4.3 TemplateStyles**

This is installed by the Ansible role. It is needed for some of the Infobox Templates imported from Wikipedia. Instructions from here: https://www.mediawiki.org/wiki/Extension:TemplateStyles
1. Download the TemplateStyles extension
`wget   https://extdist.wmflabs.org/dist/extensions/TemplateStyles-REL1_32-c3410ae.tar.gz`
This link may change in the future. For the most recent download, check:
https://www.mediawiki.org/wiki/Extension:TemplateStyles
2. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf  TemplateStyles-REL1_32-c3410ae.tar.gz  -C /var/lib/mediawiki/extensions`
3. Next, one line needs to be added to /var/lib/mediawiki/LocalSettings.php:
      `wfLoadExtension( 'TemplateStyles' );`
4. According to the Wiki, the next steps shouldn’t be needed, but I had to do them. (Without doing them I was getting errors importing Infobox Templates). Maybe try without first.
5. Install Composer
sudo apt-get install composer
6. Navigate to /var/lib/mediawiki/extensions/TemplateStyles/ and run
`sudo composer update --no-dev`
You’ll get a warning about running as root, ignore it. (Or if you’re worried about it, you can set the directory permissions to 777, run composer not as root, then restore the directory settings to 755, and ensure that all the files and directories are owned by root, not the ggwiki2019 user)

**4.4	CharInsert**

This is installed by the Ansible role. CharInsert is needed for EditTools. For more info on EditTools, took at the Setting Up EditTools section. Instructions come from here: https://www.mediawiki.org/wiki/Extension:CharInsert
1. Download the CharInsert extension
`wget https://extdist.wmflabs.org/dist/extensions/CharInsert-REL1_32-02dfa9c.tar.gz`
 This link may change. To find the newest link, go to https://www.mediawiki.org/wiki/Extension:CharInsert
2. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf CharInsert-REL1_32-02dfa9c.tar.gz -C /var/lib/mediawiki/extensions`
3. Next, lines need to be added to /var/lib/mediawiki/LocalSettings.php:
`wfLoadExtension( 'CharInsert' );`

**4.5	Gadgets**

This is installed by the Ansible role. Gadgets is needed for EditTools. For more info on EditTools, took at the Setting Up EditTools section. Instructions come from here: https://www.mediawiki.org/wiki/Extension:Gadgets
1. Download the CharInsert extension
`wget https://extdist.wmflabs.org/dist/extensions/Gadgets-REL1_32-fe3c8a7.tar.gz`
This link may change. To find the newest link, go to https://www.mediawiki.org/wiki/Extension:Gadgets
2. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf Gadgets-REL1_32-fe3c8a7.tar.gz -C /var/lib/mediawiki/extensions`
3. Next, lines need to be added to /var/lib/mediawiki/LocalSettings.php:
`wfLoadExtension( 'Gadgets' );`

**4.6	ParserFunctions**

This is installed by the Ansible role. Instructions come from here: https://www.mediawiki.org/wiki/Extension:ParserFunctions
1. Download the ParserFunctions extension
`wget https://extdist.wmflabs.org/dist/extensions/ParserFunctions-REL1_32-15fe1aa.tar.gz`
This link may change. To find the newest link, go to https://www.mediawiki.org/wiki/Extension:ParserFunctions
2. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf ParserFunctions-REL1_32-15fe1aa.tar.gz -C /var/lib/mediawiki/extensions`
3. Next, lines need to be added to /var/lib/mediawiki/LocalSettings.php:
`wfLoadExtension( 'ParserFunctions' );`
`$wgPFEnableStringFunctions = true;`

**4.7	LabeledSectionTransclusion**

This is installed by the Ansible role. Instructions come from here: https://www.mediawiki.org/wiki/Extension:LabeledSectionTransclusion
1. Download the LabeledSectionTransclusion extension
`wget https://extdist.wmflabs.org/dist/extensions/LabeledSectionTransclusion-REL1_32-a0041a7.tar.gz`
This link may change. To find the newest link, go to https://www.mediawiki.org/wiki/Extension:LabeledSectionTransclusion
2. Extract it to /var/lib/mediawiki/extensions/:
`tar -xzvf LabeledSectionTransclusion-REL1_32-a0041a7.tar.gz -C /var/lib/mediawiki/extensions`
3. Next, lines need to be added to /var/lib/mediawiki/LocalSettings.php:
`wfLoadExtension( ' LabeledSectionTransclusion ' );`

### 5. Importing Infobox Templates from Wikipedia
Infobox Templates need to be imported from Wikipedia. This needs to be done manually. These steps come from here: https://trog.qgl.org/20140923/setting-up-infobox-templates-in-mediawiki-v1-23/

**5.1	Initial Setup**

1. Install the Scribunto extension, if not already installed. Steps can be found above.
2. Install the TemplateStyles extension, if not already installed. Steps can be found above.
3. Go to the Wiki and login as the admin user.
4. Go to https://glygen.ccrc.uga.edu/wiki/index.php/Special:UserRights
5. Enter the username Admin
6. Ensure that interface administrator is checked.
7. Click Save user groups
8. Navigate to https://glygen.ccrc.uga.edu/wiki/index.php/MediaWiki:Common.css
9. Click Create Source
10. Go to https://en.wikipedia.org/w/index.php?title=MediaWiki:Common.css&action=edit and copy that source. Then paste it into the source box on the Glygen wiki.
11. Click Save page
12. Go to https://en.wikipedia.org/wiki/Special:Export and enter Template:Infobox into the Add pages manually field. Also make sure all 3 boxes at the bottom are checked.  
13. Click Export
14. Save the file.
15. Go to https://glygen.ccrc.uga.edu/wiki/index.php/Special:Import
16. Click Browse… and select the XML file exported from Wikipedia
17. For Interwiki prefix enter glygen.
18. Leave Import to default locations checked
19. Click Upload File

**5.2 Adding Additional Infoboxes from Wikipedia**

If any additional infobox templates need to be added from Wikipedia, follow the steps below.

1. Go to https://en.wikipedia.org/wiki/Special:Export and enter desired Template into the Add pages manually field. Make sure you enter it exactly, including case. For example, in the image below I used Infobox_person. Also make sure all 3 boxes at the bottom are checked.   
2. Click Export
3. Save the file.
4. Go to https://glygen.ccrc.uga.edu/wiki/index.php/Special:Import
5. Click Browse… and select the XML file exported from Wikipedia
6. For Interwiki prefix enter glygen.
7. Leave Import to default locations checked
8. Click Upload File. If any errors occur, it may be because additional extensions are required for that template.

### 6. Setting Up EditTools
EditTools is a Gadget that’s used to help with editing. It’s enabled on most major wikis. It uses the CharInsert extension and the Gadgets Extension. Both extensions are installed with ansible, and the steps for manual installation are above. The additional configuration for EditTools has to be done manually. Here are the steps:
1. Open a browser and navigate to https://www.mediawiki.org/wiki/Special:Export
2. In the Add pages manually field, enter: 
MediaWiki:Gadget-Edittools
MediaWiki:Gadget-Edittools.js
MediaWiki:Edittools
3. Check all 3 boxes at the bottom. 
NOTE: this image is missing MediaWiki:Edittools
4. Click Export
5. Save the file.
6. Go to https://glygen.ccrc.uga.edu/wiki/index.php/Special:Import
7. Click Browse and select the exported file.
8. For the interwiki prefix enter glygen
9. Click Upload File
10. Copy the following into https://glygen.ccrc.uga.edu/wiki/index.php/MediaWiki:Common.css ‘s source. (add on to what is already there):

`.mw-charinsert-buttons {
	margin-top: 10px;
	border: 1px solid #a2a9b1;
	padding: 1px;
	text-align: center;
	font-size: 110%;
}`

`.mw-charinsert-buttons a {
	color: black;
	background-color: #cde !important;
	font-weight: bold;
	font-size: .9em;
	text-decoration: none;
	border: thin #069 outset;
	padding: 0 .1em .1em;
}`

`.mw-charinsert-buttons a:hover,
.mw-charinsert-buttons a:active {
	background-color: #bcd;
	border-style: inset;
}`

`.client-js .mw-edittools-section {
	display: inline;
}`

`.client-js .mw-edittools-section input[type="button"] {
	font-size: 0.9em;
	padding-left: 1px;
	padding-right: 1px;
	margin-left: 1px;
}`

11. Edit the source of: https://glygen.ccrc.uga.edu/wiki/index.php/MediaWiki:Gadgets-definition and add the following:
* Edittools[ResourceLoader|default]|Edittools.js

12. It should now be setup. Go to Edit Source on any page and the tools should appear below the source box. You may need to do a hard refresh.

### 7. Updating MediaWiki
1. Any jobs that are queued need to be ran by navigating to `/var/lib/mediawiki/` then running `sudo php maintenance/runJobs.php`
2. Make a dir for backups: mkdir ~/mediawiki_backup. Probably smart to also make the owner and group root and root and the permissions to 600:
`sudo chown root ~/mediawiki_backup`
`sudo chgrp root ~/mediawiki_backup`
`sudo chmod 600 ~/mediawiki_backup`
3. Make a backup of the wiki database with: 
`sudo mysqldump -p --user=ggsql my_wiki > ~/mediawiki_backup/wikibackup.sql`
and also an XML backup:
`sudo mysqldump -p --user=ggsql --xml my_wiki > ~/mediawiki_backup/wikibackup.xml`
the above commands will prompt for a password, enter the password for the ggsql SQL user when prompted.
4. Backup images with:
`sudo cp -R /var/lib/mediawiki/images ~/mediawiki_backup/`
5. Backup LocalSettings.php with:
 `sudo cp /var/lib/mediawiki/LocalSettings.php ~/mediawiki/`
6. Do the install by downloading the new version with

	`cd /var/lib/` 
 
 	`wget https://releases.wikimedia.org/mediawiki/1.32/mediawiki-1.32.0.tar.gz`

	`tar -xvzf mediawiki-1.32.0.tar.gz` 

	`rm mediawiki-1.32.0.tar.gz`

	`mv -r mediawiki-1.32.0 mediawiki`

7. Copy back over LocalSettings.php and the images.
8. Change directory to /var/lib/mediawiki then run:
`sudo php maintenance/update.php`

### 8. Adding Additional Infoboxes from Wikipedia
1.	Go to https://en.wikipedia.org/wiki/Special:Export and enter desired Template into the Add pages manually field. Make sure you enter it exactly, including case. For example, in the image below I used Infobox_person. You’ll need to prefix it with Template, as shown in the image. Multiple Templates can be entered at once, just put one on each line. Also, make sure all 3 boxes at the bottom are checked.   
![](https://user-images.githubusercontent.com/35499334/59704205-91ad0480-91c9-11e9-8f52-b8b9666ef023.png)
2.	Click Export
3.	Save the file.
4.	Go to https://glygen.ccrc.uga.edu/wiki/index.php/Special:Import
5.	Go to special pages -> Import files
6.	Click Browse… and select the XML file exported from Wikipedia
7.	For Interwiki prefix enter glygen.
8.	Leave Import to default locations checked
9.	Click Upload File. If any errors occur, it may be because additional extensions are required for that template.
