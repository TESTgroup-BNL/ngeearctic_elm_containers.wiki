## Running Jupyter-Lab and Analyzing ELM Output

### Step 1. Start communication with Jupyter-Lab environment
*   In a terminal window run the following code:

```
docker run -p 8888:8888 -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output serbinsh/ngeearctic_elm_containers:elmlab_3.3.2
```
The different parts of this code are broken down by color below <br>
![Jupyter comms code breakdown](https://user-images.githubusercontent.com/72757494/194899446-8aa66ae6-ecd3-4a99-b629-bd9525395010.png)


*   Running this command will start a JupyterLab Docker environment and the terminal window will look like this:<br>
![Screen Shot 2022-09-22 at 4 33 52 PM](https://user-images.githubusercontent.com/3067369/191845739-d801c3e7-d7f0-4d06-b387-4002f41d111d.png)<br>


*   To access the JupyterLab environment just copy and paste the URL that starts with "http:// 127.0.0.1:8888/lab? token=..." from the terminal window into your browser and hit enter. Note that each time you start a JupyterLab environment, a unique URL will be generated. <br>
![Screen Shot 2022-09-22 at 4 34 53 PM](https://user-images.githubusercontent.com/3067369/191845919-49cb7b40-cd6b-4ba3-9eca-f56d366d7f05.png)<br>

*   You should then see a Jupyter-Lab environment in your browser:<br>
![Screen Shot 2022-09-22 at 4 37 44 PM](https://user-images.githubusercontent.com/3067369/191846327-3a7fe224-0bb5-4444-b2d5-033159b78460.png)


***

### Step 2. Run Jupyter Notebook scripts to look at ELM output <br>
*   After your notebook environment starts in your browser, you can open and run different notebook scripts.  You can find example scripts on the "scripts" folder on the left of the screen, e.g. <br>
![Screen Shot 2022-09-22 at 4 39 40 PM](https://user-images.githubusercontent.com/3067369/191846664-9b5993e5-9cd0-4ae9-ac4e-7f355e9151df.png)<br>

*   In the script folder, find the built-in notebook "plot_ELM_variable.ipynb". You may need to expand the sidebar menu using your cursor so that you can read the full names of the notebooks listed. You can double-click on the notebook script to open it in the viewer on the right. You will see a document open in the workspace that says "An example of reading in and plotting one variable from ELM output" and features the NGEE Arctic logo.<br>
*   At this screen shown below there are a few details worth pointing out a few details to help you navigate this tool. These are highlighted using colored arrows in the screenshot below <br>
   1.   Run Button (green arrow): Hitting this run button will activate the portion of the document currently selected by the blue sidebar. If the portion of the document is a code box, the code will be run <br>
   2.   Blue sidebar (blue arrow): This sidebar shows your current place in the document and it will move down each time you hit "run"<br>
   3.   Running code dot (pink arrow): this dot shows up when the code is currently being run. If you hit the run button and it seems like nothing happened, check to see if this dot is still present. If so, give your computer a minute to think. The dot disappears when it is done.<br>
   4.   Code box (orange arrow): The text in this box is Python code. Anything with  "#" is commented out, ie that text does not "do" anything but provides notes and context for organizing the code. In the active code portions of the text, different text colors are used to differentiate different parts of the code (function types, different kinds of input, etc).<br>
![JupyterNotebookArrows](https://user-images.githubusercontent.com/72757494/194944674-4ec34492-ae1d-45bc-ba7d-5a4d305af919.png)<br>

*   From here, you can follow the tutorial in the Python lab notebook as it takes you through finding model output, choosing a variable from the list of all available, and graphing the model output from the transient period <br>

*   Have fun exploring these graphs and don't forget to ask any questions you make have on the [Slack Channel](https://join.slack.com/t/ngeearcticmod-h6x4175/shared_invite/zt-1h48ihv5g-37Bf717HbDtaZ7Ca5PRDOA)! 
<br>

*  You can save a csv file of a particular variable by using the `to_dataframe.to_csv()` method in python - assuming your variable is contained in an array called `vardata`, you can use `vardata.to_dataframe().to_csv("output_filename.csv")`

### Step 3. Shutting down Jupyter-Lab and freeing up your terminal <br>

*  When you are finished, click on the File menu in the Jupyter-Lab environment and choose "Shut down." This will stop the web-based environment and free up the terminal window where you started it in Step 1.

<br>
<br>

### [Return to Home](https://github.com/TESTgroup-BNL/ngeearctic_elm_containers/wiki)
