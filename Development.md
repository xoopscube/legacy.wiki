# Release Process

* [New Version Release Process](New-Version-Release-Process) `[TODO]`

## Git Attributes

Git allows you to set the line ending properties for a repo directly using the text attribute in the .gitattributes file.  
This file is committed into the repo and overrides the core.autocrlf setting, allowing you to ensure consistent behaviour  
for all users regardless of their git settings.

[Git Attributes cross-platform](Development#git-attributes)

## Compatibility mode
XOOPSCube Legacy compatibility mode features a mechanism in which the XOOPSCube Web Application Platform emulates  
the older version, and mimics the XOOPS2 content management system in order to allow older or incompatible modules  
and themes to remain compatible with the newer software architecture.

## Backward compatibility
Legacy backward compatibility is a property of XOOPSCube that allows for interoperability with the older XOOPS2 system.  
It refers to the ability of newer versions of XOOPSCube to run modules or themes that worked under the previous version.

## Delegate and Preload
Artcile by @suin [Japanese](http://qiita.com/items/6859401972c568056694)

> ### Introduction
> This article describes the delegate and preload of XOOPS Cube.   
A delegate is a mechanism for delegating part of the processing to another program.   
Preload is a mechanism to enable preprocessing before module execution.   
Delegate and preload are essentially different mechanisms and can be used independently.   
In actual use, there will be many one-file hacks that use the delegate mechanism in the   
preload program to change the processing and behavior of XOOPS and modules.  
> In the explanation, this article will proceed as follows.    
First of all, I will explain about delegates.   
If you are new to delegates or want to know how to implement, read "1. Delegate".   
Next, I will explain about preload.   
See "2. Preload" for the preload mechanism and implementation method.   
Finally, I will explain about one-file hack.   
For more information on more advanced and practical methods   
of combining delegates and preloads, see "3. One File Hack".

## Smarty Template Engine

Smarty is a web template system written in PHP.  
It is primarily promoted as a tool for separation of concerns.  
Smarty is intended to simplify compartmentalization, allowing the   
front-end of a web page to change separately from its back-end.

## Framework Agnostic

XOOPSCube Legacy is framework agnostic.  
You have a free choice of CSS, JavaScript and PHP frameworks.

## Themes and Templates  

Design Frontend and Backend.  
Learn more about front-end and backend User Interface.  
[GitHub Repository Themes](https://github.com/xoopscube/themes)

## Articles 

by @kilica 

* [All designers using XOOPS Cube Legacy 2.2 knows this ! - Qiita](http://qiita.com/items/757f6e1aa4ec5c2af123)

