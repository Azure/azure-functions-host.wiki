### Overview
Please see the [ReadMe](https://github.com/Azure/azure-webjobs-sdk-script/blob/master/README.md) for an overview of this project.

The main concept in this library is the **ScriptHost**. The ScriptHost is responsible for loading one or more function script files (either Node.js or C# files) along with a companion [function.json](https://github.com/Azure/azure-webjobs-sdk-script/wiki/function.json) metadata file, and bootstrapping those functions into a running [Azure WebJobs SDK](https://github.com/Azure/azure-webjobs-sdk) **JobHost**. Global host configuration options are specified in a [host.json](http://github.com/Azure/azure-webjobs-sdk-script/wiki/host.json) metadata file in the root of the scripts directory.

If you're familiar with **JobHost** and it's use in a continuous WebJob console app, the hosting model for ScriptHost will very familiar (ScriptHost is a subclass of JobHost):

```csharp
static void Main(string[] args)
{
    ScriptHostConfiguration config = new ScriptHostConfiguration()
    {
        // path to root function script directory
        RootPath = Environment.CurrentDirectory
    };
    ScriptHost host = ScriptHost.Create(config);
    host.RunAndBlock();
}
```

The ScriptHost expects a certain file layout. There should be an individual folder **per function** containing all the scripts and metadata for the function. Function folders can contain a single script, or multiple scripts (e.g. if the function is a Node module, includes companion files that it loads, etc.) Each function folder should also include a **function.json** metadata file describing the function, how it should be triggered, etc. See the sample referenced below for an [example scripts directory](http://github.com/Azure/azure-webjobs-sdk-script/tree/master/sample).

### Samples
In the [sample](https://github.com/Azure/azure-webjobs-sdk-script/tree/master/sample) directory there are example functions that can be run to see things in action. For some of the script types, there is additional configuration needed if you want to be able to run them locally. In Azure, all of the script types will run automatically.

* **F#**: Add the path where the fsi.exe interactive F# compiler lives (e.g. C:\Program Files (x86)\Microsoft SDKs\F#\4.0\Framework\v4.0). Creating a new F# project from Visual Studio will install F#. 
* **BASH**: Add an environment variable named **AzureWebJobs_BashPath** that points to the directory containing bash.exe. If you have GitHub installed, it should be in that bin dir
* **Python**: You need to install Python, and add it to your PATH environment variable. Install the latest 3.x from https://www.python.org/downloads/windows/
* **PHP**: You need to install PHP, and add it to your PATH environment variable. Install the Thread-safe version of PHP from http://windows.php.net/download/

When running the samples you'll see output in the Console window, but it's recommended that you also open the WebJobs **Dashboard **to view your invocations. You can also use the Dashboard to replay/run functions, etc. To run the samples:

* set **WebJobs.Script.Host** as the startup project
* make sure you've set up your **AzureWebJobsStorage** and **AzureWebJobsDashboard** connection strings either as app.config connection strings, or as environment variables
* Point the host to the sample script directory by opening the project settings and in the Debug\"Start Options" section add the command line argument **..\\..\\..\\..\\sample**
* F5 to run

The sample includes a timer based scheduled job, so you will see the functions running and producing output in the console window and WebJobs Dashboard. The sample also includes Queue/Blob/WebHook functions that you can also trigger. Details on a few of the samples below.

* **TimerTrigger** - A Node.js function that is triggered every minute (via CRON expression `0 * * * * *`). Every minute, this function enqueues a message to queue `samples-fsharp` which in turn triggers _that _function to run.
* **QueueTrigger** - A Node.js function that is triggered on queue messages added to `samples-workitems`. Create this queue and add a message in the format `{ "id": 12345, "category": "Maintenance", "description": "Change the light bulb" }`. The function will write the message to an output blob at path `samples-workitems/{id}` (where `{id}` is the id value of the message.
* **BlobTrigger** - A Node.js function that is triggered on new blobs written to container `samples-workitems`. You can try this by writing a blob yourself. However, the above QueueTrigger function also writes its output to this container, so these functions are chained.
* **QueueTrigger-Batch** - A Windows batch script that is triggered on queue messages written to `samples-batch` and writes the messages as output blobs to the `samples-output` container. It uses the same message format as above (expects an `id` property).
* **ResizeImage** - A full end to end example demonstrating a Windows Batch script that is triggered on incoming image resize queue messages in queue `image-resize`, loads the image to be resized from blob container `images-original`, resizes the image (using a companion exe), and writes the resulting resized image to blob container `images-resized`. The message format is `{ "name": "harley.jpg" }` and the `name` property should match the name of a blob in `images-original`.

### Build / Test
To build everything, run the tests, and produce the output packages (Nugets and Zips), run **build** from the root. Outputs will be copied to the **bin** dir.

### Deployment
The Azure deployment model for ScriptHost is a work in progress. Eventually the ScriptHost will be installed automatically on all Azure WebApp workers, so you'll only need to deploy your scripts. However, for now, in addition to your scripts, you also have to deploy the ScriptHost binaries. There are **two options** for how you can deploy things, depending on whether you want HTTP function/WebHooks support, or just want to run standard WebJobs SDK type functions (e.g. Queue triggered functions, etc.) You can use Kudu or FTP to do the deploy.

You can get the 'AzureFunctions.zip'/'WebJobs.Script.Host.zip' packages referenced below from the latest release [here](https://github.com/Azure/azure-webjobs-sdk-script/releases).

#### Option 1 (HTTP Function/WebHook support)

If want HTTP function support, then to your WebApp you need to deploy the following. The high level here is that you'll be adding the ScriptHost runtime as a **private site extension** to your site.

1. Add your `AzureWebJobsStorage`/`AzureWebJobsDashboard` connection strings in the Ibiza portal AppSettings section of your WebApp host
2. Create a new folder `D:\HOME\SiteExtensions` in your site
3. Use Kudu Drag/Drop (or FTP) to deploy the `AzureFunctions.zip` package to that directory. In Kudu, drag the zip into D:\HOME and it will unzip things properly. You should be left with a folder `D:\HOME\SiteExtensions\AzureFunctions`
4. Restart the site so the site extension is picked up
5. In your wwww root (`D:\HOME\SITE\WWWROOT`) add your `host.json` and Function folders.
6. For HTTP functions, you'll need to add **secret files** (containing security keys used for securing your functions) to `D:\home\data\Functions\secrets`. See the example [here](https://github.com/Azure/azure-webjobs-sdk-script/tree/master/src/WebJobs.Script.WebHost/App_Data/secrets) in the repo. See the HTTP function example below which shows how a key is passed as a query string param.
7. Now that you've configured everything, to test it out you can deploy the HttpTrigger sample to your site. Just copy it in to the live site. You'll then be able to invoke your function via a URL like: `http://<your-site>.azurewebsites.net/api/httptrigger?key=9b70f4005c5c7fda292c138fba8cb8a4b3072acc`

#### Option 2 (No HTTP Function/WebHook Support)

If you don't want HTTP function support, then to your continuous WebJob folder, you need to deploy:

1. One or more **function folders** containing scripts and a single **function.json** metadata file for each function.
2. A **host.json** metadata file containing global configuration. This file should be in the root directory, peer to all the function folders. Your script layout should follow the pattern shown in [the sample](http://github.com/Azure/azure-webjobs-sdk-script/tree/master/sample).
3. A **bin** directory containing the **WebJobs.Script.Host** binaries. You can get those binaries from our [releases page](http://github.com/Azure/azure-webjobs-sdk-script/releases). Unzip the WebJobs.Script.Host.zip contents and put in your bin dir. You can also use the binaries from your own local build (see **Buid/Test** section above). There is an alternative to this (see below).
4. A **run.cmd** file in the root directory that invokes WebJobs.ScriptHost.exe (e.g. `.\bin\WebJobs.Script.Host.exe`). When the WebJob starts, this will be the entry point, the ScriptHost will start up, load all the function scripts and begin running your functions.

You deploy all this to a Continuous WebJob as you would normally for a regular WebJobs SDK job. After constructing a job directory as above, you can run it locally before deploying it to Azure.

**Alternative**: Instead of deploying the ScriptHost binaries to your job folder as in the steps above, you can opt to use the [Kudu Admin Site feature](http://github.com/projectkudu/kudu/wiki/Admin-site) which is a way of deploying bits to the Program Files directory of the sites in your App Service Plan. To use this approach:

* Deploy the WebJobs.Script.Host.zip using the Admin Site instructions linked above
* In your run.cmd file, point to the correct location (e.g. "%ProgramFiles%\AdminExtensions\%WEBSITE_ADMIN_SITEID%\WebJobs.Script.Host\1.0.0\WebJobs.Script.Host.exe")