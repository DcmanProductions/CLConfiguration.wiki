# Getting Started
Create a Variable for the Application Zip Direct Download `string url`

Create a Variable for the Version File Direct Download `string remote_version_url`

Create a Variable for the Version Key `string version_key` this is used to determine what version the application should be considering

Create a Variable for the Zip Temp Download Path `string temp_path`

Create a Variable for the Application Path `string application_path` this will be where the zip archive will be unzipped

Create a Variable for the Launch Executable `string launch_exe` this will be the application that will run after the update has completed.


Combine That in the Init Method like so `IUpdater update = Updater.Init(url, temp_path, application_path, launch_exe)`
