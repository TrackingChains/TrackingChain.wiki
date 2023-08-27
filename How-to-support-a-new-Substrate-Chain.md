# Guide on Adding a New Substrate Chain Library to Your Visual Studio Project

In this guide, you will learn how to add a new Substrate chain library (in this example, we'll consider "Shiden") to your Visual Studio project. By default, the project supports two test Substrate chains (Shibuya and ContractRococo). However, by following these steps, you can integrate any other Substrate chain library.

![Step1_DefaultChain](https://github.com/TrackingChains/TrackingChain/assets/58514549/e14696f0-48a2-46a3-b243-e279eb6fdc18)

## Step 1: Installing the Substrate Template

First, you need to create the desired chain library (Shiden). To do this, install the default Substrate template provided by the [Ajuna Substrate Chains .NET API Extensions](https://github.com/SubstrateGaming/Substrate.Chains.NET) (I would like to extend a huge thank you to Ajuna Team for their exceptional work and invaluable support throughout the implementation of this integration. Without their valuable contribution, it would not have been possible to successfully complete this project.) using the following commands in the command prompt:

```bash
cd C:\YOUR_COMPUTER_PATH\TrackingChains\TrackingChain\src
dotnet new install Substrate.DotNet.Template
dotnet new substrate --sdk_version 0.4.4 --rest_service Substrate.Shiden.NET.RestService --net_api Substrate.Shiden.NET.NetApiExt --rest_client Substrate.Shiden.NET.RestClient --metadata_websocket wss://shiden.public.blastapi.io --generate_openapi_documentation false  --force --allow-scripts yes
```
![Step2_Add_Shiden_Project](https://github.com/TrackingChains/TrackingChain/assets/58514549/56312421-80bf-4aa4-a9f3-d26e7174e291)
  
Ignore the latest errors that will be shown in the console, it's not a problem  
  
![Step3_NewProjects](https://github.com/TrackingChains/TrackingChain/assets/58514549/1555c643-3490-498c-b8ba-4b71e002cb13)

## Step 3: Organizing the Project
For better organization, create a virtual folder in Visual Studio named "Substrate/Shiden" and move the "Substrate.Shiden.NET.NetApiExt" project inside this folder.

![Step4_ShidenFolder](https://github.com/TrackingChains/TrackingChain/assets/58514549/5d7cfd9c-5ba3-4c82-9f20-5d6256b9e841)

## Step 4: Modifying the Substrate.Shiden.NET.NetApiExt Project
Open the "Substrate.Shiden.NET.NetApiExt" project file and modify the "TargetFrameworks" line to support only the .NET version being used (in this case, .NET 7):
  
From  
```xml
<TargetFrameworks>netstandard2.0;netstandard2.1;net6.0</TargetFrameworks>
```
To  
```xml
<TargetFrameworks>net7.0</TargetFrameworks>
```
Step 5: Adding a Reference to the Substrate.Generic.Client Project
In the "Substrate.Generic.Client" project, add a reference to the "Substrate.Shiden.NET.NetApiExt" project.

![Step5_AddProjectReference](https://github.com/TrackingChains/TrackingChain/assets/58514549/fe13c483-13f2-4680-9543-2617481f3e94)

Step 6: Creating Shiden Classes
Now, create the necessary classes for Shiden within the "Substrate.Generic.Client" project:

![Step6_ShidenClassCreate](https://github.com/TrackingChains/TrackingChain/assets/58514549/33e87169-a187-459d-8d93-b2160699f853)

* Clients\ShidenClient.cs
* Helpers\ShidenHelper.cs  
  
These two classes should be similar to the existing ones for ShibuyaClient and ContractRococoClient, with the only difference being the namespaces used to reflect the addition of Shiden.

Before  
![Step7_BeforeNamespace](https://github.com/TrackingChains/TrackingChain/assets/58514549/ccab70b6-6a60-4e32-9ce0-d92db70e259d)

After  
![Step8_AfterNamespace](https://github.com/TrackingChains/TrackingChain/assets/58514549/2fbe75da-8bcb-4197-912d-ec867e43f67d)

## Step 7: Adding Shiden to the Supported Chains List
Open the file "TrackingChain.Common\Enums\SupportedClient.cs" and add Shiden to the enumerator list of supported Substrate chains.

![Step9_Enum](https://github.com/TrackingChains/TrackingChain/assets/58514549/ca99b10b-186c-4360-a032-c3dfd34327cf)

## Step 8: Modifying the Chain Creation Factory

Finally, open the "Substrate.Generic.Client\SubstrateClient.cs" class and modify the switch block to include Shiden creation:

Before  
![Step10_SwitchBefore](https://github.com/TrackingChains/TrackingChain/assets/58514549/2726820b-d901-45fb-95f5-a70ccfdc6672)

After  
![Step11_SwitchAfter](https://github.com/TrackingChains/TrackingChain/assets/58514549/6cbf460d-b06b-4251-9811-7456278b1315)

With these changes, your project should be ready to support the new Substrate chain library (Shiden)!

