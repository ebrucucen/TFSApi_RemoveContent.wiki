Welcome to the TFSApi_RemoveContent wiki!

$projFileDir="...\abc"
$projFilePath="...\abc.csproj"
[xml]$projFile= Get-Content $projFilePath
$projFile= new-object System.Xml.XmlDocument
$projFile.load($projFilePath)

$list=$projFile.Project.ItemGroup
foreach($item in $list){
    $contents=$item.ChildNodes;
    $coun= $contents.Count; 
        for ($i= $coun - 1; $i -ge 0; $i--){ 
            #write-host $contents[$i].include
            if($contents[$i].Name -eq "Content"){
                $fullDir= join-path -path $projFileDir $contents[$i].include; 
                if(!(Test-Path($fullDir))){
                    write-host $fullDir; 
                    $contents[$i].ParentNode.RemoveChild($contents[$i]); 
            }
        }
    }
}
$projFile.Save($projFilePath);



----
Get-ChildItem 'D:\release' | foreach {(Select-String -Pattern ': error ' -path $_) ; (Select-String -Pattern 'Build error ' -path $_)} 
---