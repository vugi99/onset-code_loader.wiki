
### CallEvent("CodeLoaderLoad", Import_identifier, in_package, code_to_load)
* Import_identifier : The identifier of your package or code, give this identifier in your docs
* in_package : Load the code in package (str)
* code_to_load : The code to load in the other package env, has to be an str

### AddEvent("RequestCodeLoad", Import, p_name) - event called from the package that wants to load code
* Import : the package import table, check if there is one of your identifiers here
* p_name : the package that asks code

### Check if a package wants code
```lua
local im = ImportPackage(p_name)
if im then
   if im["CodeLoaderNeed<PUT AN Import_identifier HERE>"] then
        CallEvent("CodeLoaderLoad", <SAME Import_identifier HERE>, p_name, code_to_load)
   end
end
```


### Full example
```lua
local codetoload = [[_ENV["testvar"] = "(DONE IMPORT)"
    print("CODE LOADED")
]]

AddEvent("RequestCodeLoad", function(Import, p_name)
    for i, v in ipairs(Import) do
        if v == "code_loader_tester" then
            CallEvent("CodeLoaderLoad", "code_loader_tester", p_name, codetoload)
        end
    end
end)

AddEvent("OnPackageStart", function()
    for i, v in ipairs(GetAllPackages()) do
        local im = ImportPackage(v)
        if im then
            if im["CodeLoaderNeedcode_loader_tester"] then
                CallEvent("CodeLoaderLoad", "code_loader_tester", v, codetoload)
            end
        end
    end
end)
```