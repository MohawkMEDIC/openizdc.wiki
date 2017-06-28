# 1. Introduction

Thank you for your interest in the OpenIZ Disconnected Client! The disconnected client is a multi-platform immunization and medical records system which synchronizes content with a central OpenIZ Immunization Management System (IMS). If you haven't already read about OpenIZ, please see the [OpenIZ Website](http://openiz.org) for more information. 

This guide will focus on the Microsoft Windows version of the Disconnected Client, but the instructions are the same for the Android and Linux versions as well.

## 1.1 Prerequisites

In order to complete this guide, you'll need a few things:

1. Access to a server using the OpenIZ IMS 0.9.2 or higher (demo.openiz.org will work, we just haven't updated it yet)
1. A laptop or virtual machine running Microsoft Windows 7 or higher
1. The Microsoft .NET Framework 4.5.2 installed

The server you're connecting to will dictate how the finished user interface looks. That's the great thing about OpenIZ, we distribute the platform, and you can write applets which dictate its functionality. To get started with applet development see: [OpenIZ Disconnected Client Applet Template](https://github.com/MohawkMEDIC/openizdctpl). This applet will be loaded to the server where it can be downloaded by your PC. If you like you can just use the sample application provided on the template page.

# 2. Installing & Configuring OpenIZ Disconnected Client

## 2.1 Installing the Disconnected Client

You can obtain a binary release of the OpenIZ Disconnected client via the download page ( [Download v.0.9.4](https://github.com/MohawkMEDIC/openizdc/releases/edit/v0.9.4) ). Installation is a matter of accepting the license agreement following the setup instructions.

![](img/getting_started/install1.png)

![](img/getting_started/install2.png)

Once you're all ready to go, the disconnected client will launch and you'll be presented with a configuration screen.

![](img/getting_started/install3.png)

## 2.2 Joining A Realm

In order for the disconnected client to be able to access the OpenIZ server, it will have to join a realm. A realm is a collection of servers and configured applets which dictate how the OpenIZ environment behaves. Is it an immunization registry for Elbonia? Or a maternal & child health system? It really depends on the plugins installed on the server. 

In order to access this functionality we need to join a realm. The realm I'm joining is a local server which has the demo applet installed. I first enter the location of the server in the "realm id" field and customize any settings I want.

![](img/getting_started/join-realm1.png)

Please note that if you're running the IMS in a distributed or clustered mode, the realm id is the location of the AMI / Cloud Controller (the Disconnected Client will access the other servers after getting connection info from that server).

I then have to authenticate myself on the target realm.

![](img/getting_started/join-realm2.png)

If you're successful then you should see an alert informing you that your application was registered with the realm.

![](img/getting_started/join-realm3.png)

## 2.3 Data Synchronization Settings

Next we'll need to configure how the mobile application synchronizes (or doesn't). Here you will subscribe to a facility and set the polling interval.

![](img/getting_started/data-retrieve1.png)

* Data Mode - Instructs the mobile app to operate in synchronized (online/offline hybrid), online only or offline only mode.
* Synchronize On - Instructs the mobile app of triggers on which you want data synchronized. By default all of these are selected so you can leave them alone.
* Enable Polling - Which sets the pull timer. Note you can be on synchronized mode and have a poll of "never", this means that your application will need to be manually synchronized.
* Facility Subscription - This instructs the tablet to join or subscribe to data from a particular facility rather than downloading the entire dataset.

I'm going to subscribe to Good Health Hospital.

![](img/getting_started/data-retrieve2.png)

## 2.4 Other Settings

There are a variety of other settings which you can change (or leave as the default). The first is the log setting, by default the OpenIZ DC client for Windows has a log setting of Everything, which results in large log files and isn't really useful for most users. We recommend setting it to a production value.

![](img/getting_started/log-settings.png)

Next are the security settings. Here you can configure how the tablet performs authentication, hashes passwords and retains security audits. Please note that the audit retention is the retention of audits on the local device, they are always synchronized with the server when wifi or ethernet is available.

![](img/getting_started/security-settings.png)

Finally, under network settings, you can set a proxy. Proxies are required on some protected network to access and log traffic, they are also useful when debugging the application.

![](img/getting_started/net-settings.png)

## 2.5 Restart & Confirm Applet Installation

When you're done, press the "Confirm" button to save the settings. The Disconnected Client will appear to close, this is because a restart is required after initial configuration. 

Simply re-launch the application and the client will download the applets and configuration from the server. You may be asked to confirm installation of unsigned or un-trusted applets.

![](img/getting_started/confirm-install-applet.png)

You're disconnected client is all setup and downloading data from the server. My completed configuration looks pretty boring because the sample application is empty.

![](img/getting_started/complete.png)