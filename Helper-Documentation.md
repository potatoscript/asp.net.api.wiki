1. Turn on the XML documentation file
   - Right click project -> Build -> Output -> tick the `□ XML documentation File` ->
     input the document saving location `App_Data\Documentation.xml` and save the setting

2. Next go to the `Areas` folder -> HelpPage -> HelpPageConfig.cs and uncomment `cconfig.SetDocumenttationProvider`
   and change  the document address and name to `App_Data\Documentation.xml` as above setting

3. use the `///` to write comment in our project 

4. When you run the application navigate to the `https://localhost:44391/Help`
   you will saw your API documentation was done automatically by the system.
     