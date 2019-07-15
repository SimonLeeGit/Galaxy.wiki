`
// Fill out your copyright notice in the Description page of Project Settings.

using UnrealBuildTool;
using System.IO;

public class COTGame : ModuleRules
{
	public COTGame(TargetInfo Target)
	{
        PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "EngineSettings", "PhysX", "APEX", "Json", "JsonUtilities", "UMG", "MoviePlayer", "Sockets", "COTPakModule", "LoadingScreen", "AIModule", "MiniLzoCompressor", "JGYouModule", "MovieScene" });

        PrivateDependencyModuleNames.AddRange(new string[] { "Slate", "SlateCore", "MoviePlayer", "Http", "PakFile" });

        if (UEBuildConfiguration.bBuildEditor == true)
        {
            //@TODO: Needed for the triangulation code used for sprites (but only in editor mode)
            //@TOOD: Try to move the code dependent on the triangulation code to the editor-only module
            PrivateDependencyModuleNames.Add("UnrealEd");
        }

        if (UEBuildConfiguration.bWithServerCode == true && IsSupportMySQL(Target) == true)
        {
            // Support MySQL for COTGame.
            SetupMySQLSupport(Target);
            Definitions.Add("WITH_MYSQL=1");
        }
	}

    /// <summary>
    /// MySQL Connector/C name with the version.
    /// </summary>
    public string MySQLName = "mysql-connector-c";

    public void SetupMySQLSupport(TargetInfo Target)
    {
        string ModulePath = ModuleDirectory;                                                                // gets the directory path of this module        
        string ThirdPartyPath = Path.GetFullPath(Path.Combine(ModulePath, "../../Source/ThirdParty/"));     // gets the third party path of COTGame
        string MySQLDir = ThirdPartyPath + MySQLName;                                                       // gets the MySQL Connector folder path        
        string MySQLLibraryPath = MySQLDir + "/lib/";                                                       // gets the path of the lib folder        
        string MySQLIncludePath = MySQLDir + "/include/";                                                   // gets the path of the include folder     
        if (Target.Platform == UnrealTargetPlatform.Win64)
        {
            MySQLLibraryPath += "Win64/";
            string MySQLLibraryName = Path.Combine(MySQLLibraryPath, "libmysql.lib");                       // gets the file path and name of the libmysql.lib static import library        
            string MySQLDLLName = Path.Combine(MySQLLibraryPath, "libmysql.dll");                           // gets the file path and name of libmysql.dll        
            if (!File.Exists(MySQLLibraryName))                                                               
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLLibraryName));         
            }
            if (!File.Exists(MySQLDLLName))                                                                   
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLDLLName));             
            }
            PublicIncludePaths.Add(MySQLIncludePath);                                                         
            PublicLibraryPaths.Add(MySQLLibraryPath);                                                        
            PublicAdditionalLibraries.Add(MySQLLibraryName);                                                 
            PublicDelayLoadDLLs.Add(MySQLDLLName);                                                    
        }
        else if (Target.Platform == UnrealTargetPlatform.Win32)
        {
            MySQLLibraryPath += "Win32/";
            string MySQLLibraryName = Path.Combine(MySQLLibraryPath, "libmysql.lib");                       // gets the file path and name of the libmysql.lib static import library        
            string MySQLDLLName = Path.Combine(MySQLLibraryPath, "libmysql.dll");                           // gets the file path and name of libmysql.dll        
            if (!File.Exists(MySQLLibraryName))                                                               
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLLibraryName));        
            }
            if (!File.Exists(MySQLDLLName))                                                                  
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLDLLName));            
            }
            PublicIncludePaths.Add(MySQLIncludePath);                                                          
            PublicLibraryPaths.Add(MySQLLibraryPath);                                                        
            PublicAdditionalLibraries.Add(MySQLLibraryName);                                                 
            PublicDelayLoadDLLs.Add(MySQLDLLName);                                                    
        }
        else if (Target.Platform == UnrealTargetPlatform.Mac)
        {
            MySQLLibraryPath += "Mac/";
            string MySQLLibraryName = Path.Combine(MySQLLibraryPath, "libmysqlclient.a");                   // gets the file path and name of the libmysqlclient.a static import library
            string MySQLDLLName = Path.Combine(MySQLLibraryPath, "libmysqlclient.dylib");                   // gets the file path and name of libmysqlclient.dylib 
            if (!File.Exists(MySQLLibraryName))
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLLibraryName));
            }
            if (!File.Exists(MySQLDLLName))
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLDLLName));
            }
            PublicIncludePaths.Add(MySQLIncludePath);                                                        
            PublicLibraryPaths.Add(MySQLLibraryPath);                                                     
            PublicAdditionalLibraries.Add(MySQLLibraryName);                                                  
            PublicDelayLoadDLLs.Add(MySQLDLLName);                                                   
        }
        else if (Target.Platform == UnrealTargetPlatform.Linux)
        {
            MySQLLibraryPath += "Linux/";
            string MySQLLibraryName = Path.Combine(MySQLLibraryPath, "libmysqlclient.a");                   // gets the file path and name of the libmysqlclient.a static import library
            string MySQLDLLName = Path.Combine(MySQLLibraryPath, "libmysqlclient.so");                      // gets the file path and name of libmysqlclient.so   
            if (!File.Exists(MySQLLibraryName))                                                               
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLLibraryName));        
            }
            if (!File.Exists(MySQLDLLName))
            {
                throw new BuildException(string.Format("{0} could not be found.", MySQLDLLName));
            }
            PublicIncludePaths.Add(MySQLIncludePath);                                                        
            PublicLibraryPaths.Add(MySQLLibraryPath);                                                    
            PublicAdditionalLibraries.Add(MySQLLibraryName);                                              
            PublicDelayLoadDLLs.Add(MySQLDLLName);                                                  
        }
        else
        {
            throw new BuildException(string.Format("{0} have not been supported.", Target.Platform));
        }
    }

    public bool IsSupportMySQL(TargetInfo Target)
    {
        return (Target.Platform == UnrealTargetPlatform.Win64) ||
            (Target.Platform == UnrealTargetPlatform.Win32) ||
            (Target.Platform == UnrealTargetPlatform.Mac) ||
            (Target.Platform == UnrealTargetPlatform.Linux);
    }
}
`