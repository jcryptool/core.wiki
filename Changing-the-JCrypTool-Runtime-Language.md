In Eclipse, JCrypTool is automatically launched in the language defined in your operating systems regional settings. We recommend creating specialized runtime menu entries for both supported languages, English and German. 

Doing this is easy: launch JCrypTool as described in the [[Getting started as a JCrypTool Developer|Getting-started-as-a-JCrypTool-Developer]] guide once. This creates the initial run menu entry. 

Now open the **Run Configurations** dialog and select the created JCrypTool entry. Change the name to e.g. _JCrypTool (English)_ and switch to the _Arguments_ tab. Watch out for the **-nl** attribute in the _Program arguments_ textbox. Change this to **-nl en** and click the **Apply** button. Now click on the **Duplicate** icon in the upper left to duplicate the run menu entry. Name this entry _JCrypTool (German)_ and switch again to the _Arguments_ tab. Change the -nl attribute to **-nl de** and click **Apply** again.

That's it, just close the run configurations dialog and select the appropriate entry to run JCrypTool in the desired language.