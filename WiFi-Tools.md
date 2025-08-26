The WiFi Password Recovery tool is a feature integrated within InternetTest Pro, a comprehensive suite of tools designed to empower Windows users with insights into their internet connection and network environment. Developed to offer convenience and security, this feature facilitates the retrieval of stored WiFi passwords for networks previously connected to by the user's device. This capability proves invaluable in various scenarios, including forgotten passwords, new device setups, and network sharing endeavors.

## Overview

InternetTest Pro's WiFi Password Recovery tool addresses common challenges encountered by users in managing their network credentials. Whether users have forgotten a password, require it for setting up a new device, or wish to share it with others, this feature simplifies the process by providing easy access to stored WiFi passwords.

## Features

### 1. Retrieve Saved WiFi Networks and Passwords


<img width="950" height="600" alt="Users can refresh the list using the Refresh button" src="https://github.com/user-attachments/assets/004885c1-3098-432f-a244-8ea474b592ab" />


InternetTest Pro's WiFi Password Recovery tool enables users to effortlessly obtain a comprehensive list of all saved WiFi networks along with their corresponding passwords. This functionality proves invaluable in scenarios where users need to access previously connected networks but have misplaced or forgotten the credentials.

### 2. Export options

<img width="950" height="600" alt="You can copy WiFi information as text or export it as a QR Code. You can also export all WiFi profiles to a specific folder" src="https://github.com/user-attachments/assets/d28823bd-9d63-42ab-b275-d4787e6f5c2c" />


With the clipboard copy feature, users can easily copy all WiFi information, including network names and passwords, to the clipboard with a simple click.

InternetTest Pro also offers the ability to export WiFi network data to a designated folder using the `netsh wlan` export command. This feature allows users to archive and organize network information for future reference or sharing purposes. You can easily backup your WiFI information using this feature.

### 4. Search Functionality

<img width="950" height="600" alt="The search box allows users to quickly find a network" src="https://github.com/user-attachments/assets/76fc72af-8386-493e-a065-008ec7557f16" />


The WiFi Password Recovery tool incorporates a robust search feature, empowering users to quickly locate specific saved networks from the comprehensive list.

### 5. Detailed view

<img width="950" height="600" alt="The detailed view includes several relevant information" src="https://github.com/user-attachments/assets/87132a74-7ede-41f9-9611-1c5e6ab7c58d" />


The detailed view provide users with all important information that they may find relevant about the network. It can be toggled using the chevron next to the network's name.

## How does it work?

The WiFi Password Recovery tool operates by accessing the stored WiFi passwords within the user's device. It uses the `netsh` Windows utility command to export the currently stored WiFi networks information to a temporary folder where each network is stored in a separated XML file. To be more precise, it runs the following command:

```bat
cmd.exe /c netsh wlan export profile "key=clear" folder="path/to/temp/file"
```

Then, for each exported file, InternetTest Pro extract all relevant information and displays it to the user.
