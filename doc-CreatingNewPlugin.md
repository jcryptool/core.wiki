#Creating a new Plug-in

After creating a new (crypto) plug-in, this plug-in must be added to one of our features in order to be shipped with the next JCrypTool release. Simply open the feature.xml of the corresponding feature (all feature projects end with *.feature*), switch to the Plug-ins tab and use the *Add...* button to add your feature. In case your plug-in has a dependency on another new plug-in (like a supporting third party library), this plug-in must be added in the same way to the same feature.

This does ship your plug-in with the next release. However, it does not update your runtime configuration (your plug-in is therefore not available when you launch your local JCrypTool version via the run menu in Eclipse). You need to update your run menu configuration and add your plug-in manually:

1. open your *Run Configurations* dialog and select the JCrypTool entry
2. switch to the *Plug-ins* tab
3. look for your plug-in in the *Workspace* section and select the checkbox
4. click on the *Apply* button and *Run* your local JCrypTool
