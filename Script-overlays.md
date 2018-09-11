# Setting up browser source overlay from scripts
This guide assumes that you have installed a Chatbot script that includes an html overlay and that the script tab is set up properly. If you need a guide for that you can find one over [HERE](https://www.youtube.com/watch?v=l3FBpY-0880)

- [Insert API key](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Script-overlays#insert-api-key)  
- [Locate html URL](hhttps://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Script-overlays#locate-html-url)  
- [Add overlay to streaming software](https://github.com/StreamlabsSupport/Streamlabs-Chatbot/wiki/Script-overlays#add-overlay-to-streaming-software)  

## Insert API key
In Streamlabs Chatbot head over to the Scripts tab and locate the script you are setting up the overlay for. Right click said script and press `insert API key`, in the image below I decided to insert the API key for the CLP script.  
![](https://i.gyazo.com/1d55b57ea0b9e75e297780e8fbb7bd5e.gif)  
  
A popup message will appear confirming the insertion of the API key, here simply press `Yes`  
![](https://i.imgur.com/RGMMiys.png)


During this step it's also recommended to double check that the script is enabled.  
![](https://i.imgur.com/TMaUhdL.png)


## Locate html URL
Scripts with animations or alert style overlays come with an html file that needs to be added to your streaming software. In order to locate this file you want to follow the steps below
- Right click on the selected script
- Select `open scripts folder`
- Go into the folder named the same as the script
- Double-click on the html file  
  
You can identify the html file in two ways, in the filename if you show file extensions and in the type if you don't show file extensions.  
![](https://i.imgur.com/cmNeyhY.png)  
  
Now that the file is open it's completely normal to just see a blank page. Just copy the entire URL of the file to your clipboard so it's ready for the next step.   
![](https://i.imgur.com/iS1GM8q.png)  

## Add overlay to streaming software
The final step to do is to add a new source in your streaming software, you want to add a browser source and insert the URL. You want to leave all the other settings in the browser source properties to default and make sure that `use local file` is **unchecked**.  
  
Here is an example of how the properties for the browser source in Streamlabs OBS would look using the URL I copied earlier.
![](https://i.imgur.com/8aDxlvg.png)  
  
  
### Done  
You are now all set up to use overlays from scripts in your stream, enjoy!