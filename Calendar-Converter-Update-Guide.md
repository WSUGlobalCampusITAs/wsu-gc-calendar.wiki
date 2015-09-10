# Calendar Converter
Update Guide


Written by:
David Lystad
Last Updated: September 10, 2015
  

## Table of Contents


Section					
1.	Introduction			
2.	Project Description		
2.1.	 Overview			
2.2.	 License			
2.3.	 Design				
2.4.	 Specifications			
3.	Update Procedures		
3.1.	 Overview			
3.2.	 Making Changes			
3.3.	 Testing				
3.4.	 Publishing Procedures		
4.	References and Abbreviations	
4.1.	 References				
4.2.	 Definitions				
4.3.	 Abbreviations			
 
 

## 1.	Introduction

The Calendar Converter Project was created at Washington State University Global Campus, for use in updating dates within courses when changing between semesters. It was intended to replace an excel spreadsheet, and to allow additional features to be added. 

## 2.	Project Description

### 2.1.	Overview

The Calendar Converter Project was created at WSU Global Campus, for use by ITAs in the updating of course schedules within Blackboard. The project was started to replace a calendar conversion spreadsheet that the ITAs had previously used. The original spreadsheet layout, while effective, was difficult to use and could be time consuming. The spreadsheet was also limited in its ability to adjust for varying lengths of semesters. The project also added the ability to add features such as individual week views, and full semester views. The overall goal of the CC software was to improve upon the productivity of ITAs in the General Maintenance process. 


### 2.2.	License

The CC software is licensed under the Apache License, Version 2.0 (the "License"); 
You may not use this software except in compliance with the License.
You may obtain a copy of the License at
http://www.apache.org/licenses/LICENSE-2.0
Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.



### 2.3.	Design

2.3.1.	Overview
This section provides the specific design implementation used in the creation of the CC software. 

2.3.2.	Architecture

The CC software was built using the MVVM design pattern. It makes use of the features of WPF to implement the necessary data and command bindings to facilitate the MVVM design. 

2.3.3.	Coding Conventions

2.3.3.1.	Overview
The following are descriptions of the various design conventions used to ensure appropriate flow, and ease of identification of various objects within the code. 

2.3.3.2.	Class Declarations
Classes are defined with all of the first letters of words capitalized similar to this: class ViewModelBase

2.3.3.3.	Variable Declarations
Member variables are declared by starting with and underscore and a lower case letter, followed by a descriptive name with every other word capitalized, similar to this: int _numberOfWeeks;

2.3.3.4.	Property and Method Declarations
Property and Method Declarations follow the same convention as the class declarations, except they are more descriptive, and properties should mimic the member variable they reference except the underscore and first lowercase letter. 

2.3.3.5.	Formatting
All classes should contain regions to facilitate easy navigation of objects, as well as logical grouping of objects. The regions should follow this order, excluding unnecessary headings and adding subheadings as needed: 
	Member Variables
	Constructors
	Properties
	Member Methods
Event Handlers

### 2.4.	Specifications

2.4.1.	Functional Requirements
2.4.1.1.	Shall accept old and new semester start dates
2.4.1.2.	Shall accept varying number of semester lengths
2.4.1.3.	Shall allow breaks to be included
2.4.1.4.	Shall allow breaks to be ignored
2.4.1.5.	Shall provide view of weeks
2.4.1.6.	Shall provide view of entire semester

2.4.2.	Non-Functional Requirements
2.4.2.1.	Shall be update-able by ITA Staff
2.4.2.2.	Shall work on Windows 7 and 8
2.4.2.3.	Shall be built using update-able design
 
## 3.	Update Procedures

### 3.1.	Overview

This Section provides information regarding the methods by which you can update the CC software. 

### 3.2.	Making Changes
If changes are needed within the Calendar Converter program this can be accomplished by accessing the GitHub repository. To access the repository, you will need a GitHub account (which is free) as well as access to the organization. Access can be obtained by contacting the Organizations Administrator that is listed on the Calendar Converter wiki within Sharepoint. 
Once you have access to the GitHub repository, you may then clone the repository into Visual Studio. For detailed instructions on cloning into Visual Studio from GitHub see this link http://blogs.msdn.com/b/visualstudioalm/archive/2013/01/30/getting-started-with-git-in-visual-studio-and-team-foundation-service.aspx

### 3.3.	Testing

It is highly encouraged that after making any kind of changes to the calendar converter program to thoroughly test any changes, as well as testing original features before re-publishing the updated program. This can help to minimize negative user feedback, and provide a smooth environment. No formal Unit or Automated testing has been added to this project, but is highly encouraged as a future project. 

### 3.4.	Publishing Procedures
If new features have been added, or if a bug has been fixed it is then necessary to publish the changes, so that the installed programs can then update. Keep in mind that making many changes to rapidly will force users to provide administrator access to update the program. For this reason it is a best practice to only publish updates for major changes, or for bug fixes. 
To publish the updated program follow this procedure:
1.	First have the project open within Visual Studio. 
2.	Make certain that the main project is selected. 
3.	Open the Build Menu, and select Publish Calendar Converter
4.	Make certain that the specified location is as follows:
 
\\eusfiles.ad.wsu.edu\Shared\COURSE DEVELOPMENT\ITA Individual Folders\Checklists\Calendar Converter\

5.	Click Next
6.	Select “From a UNC path or file share” and specify the UNC path to be:

\\eusfiles.ad.wsu.edu\Shared\COURSE DEVELOPMENT\ITA Individual Folders\Checklists\Calendar Converter\ 
(This is the K drive of the work computers)

7.	Click Next
8.	Select “Yes, this application is available online or offline”
9.	Click Finish to publish the update. 

## 4.	References, Definitions and Abbreviations
### 4.1.	References

MSDN Library - https://msdn.microsoft.com/
Apache Open Source License - http://www.apache.org/licenses/LICENSE-2.0
GitHub – http://www.github.com
GitHub Help – http://help.github.com

### 4.2.	Definitions

4.2.1.	View – Represents the user interface. 
4.2.2.	Model – Data model used in formatting specific data
4.2.3.	ViewModel – C# classes used to process data from the model repository, and present it in a format that can be displayed by the View

### 4.3.	Abbreviations

The following abbreviations and acyronyms are used within this document. 
•	CC – Calendar Converter
•	MVVM – Model View ViewModel Design Pattern
•	WSU – Washington State University
•	WPF – Windows Presentation Foundation

