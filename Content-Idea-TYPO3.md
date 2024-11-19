## Advanced Fluid debugging with includekrexx
TYPO3 is using Fluid as a templating engine to display the website on the frontend. The TYPO3 13 LTS release will use Fluid v4. TYPO3 is providing the f:debug ViewHelper to help integrators with this task.
A modern templating engine like Fluid works more and more with objects. Objects have traditionally getter methods to provide the template with values. These methods may not be visible in the f:debug ViewHelper, because only class properties are displayed. The community extension includekrexx aims at solving this problem by offering advanced debugging features like getter analysis, logging, code snippet generation and much more. This article describes the usage of this extension and its main features.

## Getter debugging
The main problem with f:debug is, that it does not resolve getter methods of objects. It simply looks at class properties and displays them. Includekrexx instead goes through the object methods. When determining the result of these methods, it does not call these methods. Instead, it tries to discern the return value by looking at the class structure and by parsing the source code of the objects.

![Fluid getter with code generation](https://private-user-images.githubusercontent.com/11192910/387173633-b6aa0195-d010-4735-9213-d9e9f3e50bec.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE5OTk1NDAsIm5iZiI6MTczMTk5OTI0MCwicGF0aCI6Ii8xMTE5MjkxMC8zODcxNzM2MzMtYjZhYTAxOTUtZDAxMC00NzM1LTkyMTMtZDllOWYzZTUwYmVjLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTE5VDA2NTQwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMyZDZlNWRmOWQ3MzNkMzQxMGZhYTY0YmFjOTgwZGVmMTVhYTQ4YTk1YmUyMWVhMDZjMjhlMGUxNzQ2OWJjZmUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.haFQQdFPhcG0kUhj-TxeiX_YT0EM7-oSmt9o9W6OHps)  
Fluid getter with code generation

The advantage of this is simple: You cannot access something that you do not know about. An integrator/developer should know about all the possibilities that they have.
Includekrexx also provides a code snippet to reach the desired value.

## Beyond normal Getter
Just because a method name starts with “get”, it does not mean that you can use it in a Fluid template. Every method that requires a parameter cannot get used directly. But this is not a problem when VHS is installed. Includekrexx provides the code to call these methods, as well as additional data about it.

Simply copy the generated snippet into the template and fill out the argument values.

![Fluid method analysis](https://private-user-images.githubusercontent.com/11192910/387173711-d42df2a9-4bc9-4cf4-bb6a-96fdbcf1ab61.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE5OTk1NDAsIm5iZiI6MTczMTk5OTI0MCwicGF0aCI6Ii8xMTE5MjkxMC8zODcxNzM3MTEtZDQyZGYyYTktNGJjOS00Y2Y0LWJiNmEtOTZmZGJjZjFhYjYxLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMTklMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTE5VDA2NTQwMFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQxMWViYjIxMjQwMWIzNDM3YzVkNzgwNTQ4YmE3ZjcwZmEyZmFiNWU1ODY2Yjc1ZTEyNDg4YTIzZmM0MjYzODgmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.gB3alJoJ0epo2O8pHYE5XONKyAlWNUp44EYsZOOhcq0)  
Fluid method analysis

## Usage
There is no need to declare the Fluid namespace in the file header. Includekrexx is ready to use after installation.
For debugging we have two ViewHelpers.
* <krexx:debug>  
Sends everything directly to the frontend (unless configured otherwise).
* <krexx:log>  
Creates a log file, which is accessible in the backend module or the admin panel.

## Installation in development context only
Debugging a live site is generally a bad idea. This will only lead to trouble.

You can install includekrexx on your local DDEV by simply adding includekrexx as a development requirement:  
`ddev composer require --dev brainworxx/includekrexx`

If your deployment process uses Composer, it must use  
`composer install --no-dev`  
to make sure that no development software will get installed on the live system.

Finally, a Git Hook blacklisting the word “krexx” is helpful to prevent any debug statements getting deployed.

## Access logfiles
The logfiles are easily accessed in the backend module. The file list offers some meta data about the file and will be updated as soon as new files are available.

![Backend access to logfiles](https://private-user-images.githubusercontent.com/11192910/387173771-ed4901f9-45d7-4a05-8020-121e9bfdf1ee.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE5MjU3MjMsIm5iZiI6MTczMTkyNTQyMywicGF0aCI6Ii8xMTE5MjkxMC8zODcxNzM3NzEtZWQ0OTAxZjktNDVkNy00YTA1LTgwMjAtMTIxZTliZmRmMWVlLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTE4VDEwMjM0M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM4YzY0MmVkNWM2NTIzMzQwYWIxMTFiM2RjOWQwMWNmYzI2YjJmN2RhYTAzYTJjZjcwNjZhYTUwOWY3ZDU5NDMmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.QyjIyt0lPVKqF5ZBEmkmAGNygo9e6BnNzzJN7iPwGIQ)  
Backend access to logfiles

If you don't want to use the backend module, you can also use the integration in the admin panel.

![Admin panel integration](https://private-user-images.githubusercontent.com/11192910/387173794-616c6cf4-dbc5-49c5-8248-1116d798ed30.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE5MjU3MjMsIm5iZiI6MTczMTkyNTQyMywicGF0aCI6Ii8xMTE5MjkxMC8zODcxNzM3OTQtNjE2YzZjZjQtZGJjNS00OWM1LTgyNDgtMTExNmQ3OThlZDMwLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTE4VDEwMjM0M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWQxODg2MzdhYWFlNWJiNGYzMDY2ODNhZGMzMmVlNDhlY2FiODIxOWU4YjE1NTE1OWRlYWU5MjRiYTJiMTkyNjQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.SmHNrujC0sAswGGLFbGvCPARpGWBnloUTglMPWUHKDc)  
Admin panel integration

## Configuration
The extension comes preconfigured which should cover most use cases. But if you want, you can change all settings in the backend module. There is a popup in the [i] button with a short explanation text about each setting.

![Backend Settings](https://private-user-images.githubusercontent.com/11192910/387173750-04cad8a6-1b46-44b0-9049-9d0dde3d58c9.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MzE5MjU3MjMsIm5iZiI6MTczMTkyNTQyMywicGF0aCI6Ii8xMTE5MjkxMC8zODcxNzM3NTAtMDRjYWQ4YTYtMWI0Ni00NGIwLTkwNDktOWQwZGRlM2Q1OGM5LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDExMTglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQxMTE4VDEwMjM0M1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE1MDljN2RhNjBiZWVhY2Q5MzMwYjQ1OGNmZGYyMTM0ZjU4MWE0YTBiOWFlYzA3NTMwM2E1Nzc1ZjIxZDlmNTEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.mAHINeeqAXnayWU3_2TdWD3Gz2gz616uZn30EMVO0T8)  
Backend Settings

## Inspiring people to share
The extension includekrexx has been around for over 10 years, originally as a PHP debugger. Development of the fluid debugger has started with v1.3.3 back in June 2015 and was finished with v2.2.0 in April 2017.
If you want to test includekrexx, you can find it in the [TYPO3 Extension Repository](https://extensions.typo3.org/extension/includekrexx/), on [Packagist](https://packagist.org/packages/brainworxx/includekrexx) and on [GitHub](https://github.com/brainworxx/kreXX-TYPO3-Extension). A software can only be as good as external feedback is. You can really help us out by providing bug reports and feature requests on our [GitHub issue tracker](https://github.com/brainworxx/kreXX-TYPO3-Extension/issues).