The below wraps up the method to take a user to a component that is inside a Navigation Collection.

`class Navigator`
   `method goToNavigationCollectionItem(&navigationCollectionName As string, &linkName As string, &newWindow As boolean);`
`end-class;`

`/* Parameter values can be found at:`
   `PeopleTools > Portal > Structure and Content`
   `Portal Objects > Navigation Collections`
   `&navigationCollectionName  'Folder Administration > Name'`
   `&linkName                  'Content Reference > Link Information > Name'`

   `Example: Self Service > My Absences > Manage Absence`
   `import XX_UTILITIES:Navigation:Navigator;`
   `Local XX_UTILITIES:Navigation:Navigator &Navigator;`
   `&Navigator = create XX_UTILITIES:Navigation:Navigator();`
   `&Navigator.goToNavigationCollectionItem("XX_ABSENCE_SELF_SERVICE_DFA", "XX_S201703301618254966887417", true);`
`*/`
`method goToNavigationCollectionItem`
   `/+ &navigationCollectionName as String, +/`
   `/+ &linkName as String, +/`
   `/+ &newWindow as Boolean +/`
   `Local string &url;`
   `&url = GenerateComponentContentURL(%Portal, %Node, MenuName.NUI_FRAMEWORK, %Market, Component.PT_AGSTARTPAGE_NUI, Page.PT_AGSTARTPAGE_NUI, "U");`
   `&url = &url | "&CONTEXTIDPARAMS=TEMPLATE_ID:PTPPNAVCOL";`
   `&url = &url | "&ICMDListSlideout=true";`
   `&url = &url | "&AJAXTransfer=Y";`
   `&url = &url | "&scname=" | &navigationCollectionName;`
   `&url = &url | "&ptgpid=" | &linkName;`
   `If &newWindow Then`
      `ViewContentURL(&url)`
   `Else`
      `ViewURLTop(&url)`
   `End-If`
`end-method;`
