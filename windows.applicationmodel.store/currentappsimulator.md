---
-api-id: T:Windows.ApplicationModel.Store.CurrentAppSimulator
-api-type: winrt class
---

<!-- Class syntax.
public class CurrentAppSimulator
-->

# Windows.ApplicationModel.Store.CurrentAppSimulator

## -description
Defines methods and properties used to instantiate an object that you can use to get simulated license info during testing.

> [!IMPORTANT]
> The **CurrentAppSimulator** class has not been actively developed since Windows 10 and is now deprecated. It will stop working on Windows 10 and later starting January 12, 2027. After that date, calls to **CurrentAppSimulator** will fail at runtime. To test in-app purchases and trials, migrate to the [Windows.Services.Store](../windows.services.store/windows_services_store.md) namespace. For more information, see [In-app purchases and trials](/windows/uwp/monetize/in-app-purchases-and-trials).

> [!NOTE]
> The other types in the [Windows.ApplicationModel.Store](windows_applicationmodel_store.md) namespace have not received new features since the initial release of Windows 10, but they remain supported and will continue to function. If your project targets **Windows 10 Anniversary Edition (10.0; Build 14393)** or a later release, we recommend that you use the [Windows.Services.Store](../windows.services.store/windows_services_store.md) namespace instead.

## -remarks
Until the app has been listed in the Microsoft Store, the [CurrentApp](currentapp.md) object won't work in the app. Use the CurrentAppSimulator to test your app's licensing and in-app products while you develop your app. After you test your app, and before you submit it to the Microsoft Store, you must replace the instances of CurrentAppSimulator with [CurrentApp](currentapp.md). Your app will fail certification if it uses CurrentAppSimulator.

When the CurrentAppSimulator is used, the initial licensing state of the app is described in a file named WindowsStoreProxy.xml. CurrentAppSimulator methods that alter the license state, for example by buying a license or handling an in-app purchase, only update the license state of the object in memory. The contents of WindowsStoreProxy.xml are not changed. When the app starts again, the license state reverts to what is described in WindowsStoreProxy.xml.

For more information about the WindowsStoreProxy.xml file, see [Using the WindowsStoreProxy.xml file with CurrentAppSimulator](/windows/uwp/monetize/in-app-purchases-and-trials-using-the-windows-applicationmodel-store-namespace).

## -examples

## -see-also
[Store sample ()](https://github.com/Microsoft/Windows-universal-samples/tree/win10-1507/Samples/Store), [Trial app and in-app purchase sample ()](https://github.com/microsoftarchive/msdn-code-gallery-microsoft/tree/master/Official%20Windows%20Platform%20Sample/Trial%20app%20and%20in-app%20purchase%20sample)
