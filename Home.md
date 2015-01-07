# 1. This tutorial, we show a demo how to the BenchImage work with MpOS framework.

Technologies used:
* Clone the MpOS project from github
* Windows 8.1 (x64) Professional (for Linux and Mac OS X only Android side works)
* Android side:
+ Eclipse Platform 4.2.1v with ADT 23.0.x
+ Oracle Java SDK 8.x (for any OS)
+ Android SDK installed (API 19 or above)

* Windows Phone side:
** Visual Studio Professional 2013 (with Update 4) or Community 2013 (not tested)
** Visual Studio SDK 2013 (with Update 4)
** Windows Phone emulators (need Win 8.1 x64 Pro with client Hyper-V installed)


1.1. First import the Android components on Eclipse ADT (with you know how to do it jump to section 1.2)

Import -> Git -> Projects from Git

 <image>

Click in “Local” and “Add” a repository

 <image>

Selected the path where Project was cloned and clicked in Finish

 <image>

Selected the repository cloned and click “next”

 <image>

Choose “Import existing projects” and click “Next”

 <image>

Selected the “BenchImage2” and “MpOS API” to import and click in “Finish”

 <image>

You’ll see the projects “BenchImage2” and “MpOS API” on eclipse workspace. In BenchImage2 has an MainActivity to start the mobile app. In “assets” folder has many resources among them a “dep” folder with benchimage.jar which was generated from this application and dependencies. This jar's application can be generated in BenchImage2 -> Export -> Jar File. Finally, the MpOS API is a Library Project where you attach your Project to use the MpOS components, this project has been attached on the BenchImage2.

PS: For test the BenchImage2 app is recommended to run in device using the Android 4.0.x or above, because some services like Discovery service using the multicast and maybe the emulator not support this feature. Execute the BenchImage2 app after the start the MpOS Platform.



1. Next step is import the Windows Phone components to VS 2013 on Eclipse ADT (with you know how to do it jump to section 1.3)

On cloned Project was a folder called “Windows phone” and click on “MpOS.sln” for open project on VS 2013.

PS: For test the BenchImage2 app is recommended to run in device using the Windows Phone 8.x or above. Be sure to check if your WiFi network has support multicast. Execute the BenchImage2 app after the start the MpOS Platform.



1.3)	1. Next step execute the MpOS Plataform on Prompt. You need to navigated to cloned Project -> plataform -> executables

Execute this command: java -jar mpos_plataform.jar

PS: Didn’t forget to permit or disable the firewall application. To kill the application on Prompt is using the “Ctrl+C”
1.4)	

.4. Finally, execute the BenchImage2 app from Android using the Eclipse ADT and from Windows Phone using the VS 2013. On MpOS Plataform CLI you’ll see the multicast and deploy service working. When you load the app, selected on: 
“Filtro” -> Original to Cartoonized;
“Processamento” -> Local to Cloudlet; 
Press “Inicia” to starting the offloading application and as resulting you’ll see the figure with cartoonizer filter.

PS: On system monitor maybe you’ll see the high network activity and fast app executing when compared with “Local” executing on “Processamento”.