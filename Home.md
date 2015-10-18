Welcome to the flux-falcor-todo-dotnet wiki!

For falcor-router to work we need iisnode to be enabled.

Inside you iis express "applicationHost.config" file

add `<section name="iisnode"/>` to system.webServer configuration sectionGroup.

add `<add name="iisnode" image="C:\Program Files (x86)\iisnode-express\iisnode.dll" />` to globalModules section

add `<add name="iisnode" />` to mudules section.
