## NGEE-Arctic: AK-K64G simulation example 2 - Parameterization

This example 2C runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located, Using user-provided soil physical properties, `PCT_SAND`, `PCT_CLAY`, `ORGANIC`,  to allow ELM derive its soil hydraulic (and thermal) parameters, namely `Clapp-Hornberger` constants. 

(1) It will start from an initial restart file from after-final-spinup in [regular run of a site](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site), but with option ``` --site_name=kougarok``` 

(2) It will modify `surfdata.nc`, land surface properties for ELM to read, in a temporary work directory.

(3) Re-run ELM, using newly-generated `surfdata.nc`. 

(4) Check soil moisture or temperature output in jupyter notebook. 

REPEAT (2)-(4), for purpose to obtain a reasonbly well soil moisture simulation for site if observed. <br>


### I. Parametering ELM Demo Example C


**NOTE that** this demo is using methods same as [Leaf parameter SLA modification](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2a:-Modifying-the-vegetation-parameter-Specific-Leaf-Area#ngee-arctic-ak-k64g-simulation-example-2---parameterization), BUT here land surface properties of SOIL are modified.

**STEP 1. Prior to modification**, inspect previously simulated soil moisture simulation in Jupyter Notebook, such as following:

- Open `/scripts/plot_ELM_variable.ipyn`, and click that `restart the kernel & run all cells` button, ![image](https://user-images.githubusercontent.com/1952960/187474905-b5704c79-174c-4c1d-8467-00bb6a8e7ffd.png). 

- Scrolling down to dropdown box of `Choose Case Name`, choose a previously-run case, such as:

<br>

<img width="1189" alt="Screen Shot 2022-10-10 at 8 39 58 PM" src="https://user-images.githubusercontent.com/1952960/194973421-9fee4001-b80d-4491-9787-28b0045b7571.png">

<br>

- Scrolling down to dropdown box of `Choose Output File`, and Click-Pickup `ELM_output.nc`,

<br>

<img width="828" alt="Screen Shot 2022-10-10 at 8 52 12 PM" src="https://user-images.githubusercontent.com/1952960/194974628-f93d407d-c61b-4bd1-97f9-fd9e7a3408e5.png">

<br>

<br>

- And further Scrolling down to dropdown box of `Choose Variable Name`, and Click-Pickup `H2OSOI`, volume fraction of soil water (for all soil layers), from drop-down box. 

<br>

<img width="832" alt="Screen Shot 2022-10-10 at 8 53 48 PM" src="https://user-images.githubusercontent.com/1952960/194975002-42f2d75d-1b98-4aca-bd8f-3901923d2eb3.png">

<br>

<br>

<br>

   AND, then Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`.

<br>

<img width="1190" alt="Screen Shot 2022-10-10 at 8 54 15 PM" src="https://user-images.githubusercontent.com/1952960/194974398-4bad916e-3384-4476-a784-bf7c9e330048.png">

<br>

<br>

  **Similarly**, if choose variable name `TSOI`, soil temperature for all layers, it will show like:
<br>

 <img width="1196" alt="Screen Shot 2022-10-10 at 8 55 10 PM" src="https://user-images.githubusercontent.com/1952960/194975152-19cd90f1-9a51-4404-aeb7-48bcb88f043a.png">

<br>

<br>

<br>

**STEP 2. Modifying ELM soil physical properties, `PCT_SAND`, `PCT_CLAY`, and/or, `ORGANIC`, to adjust hydraulic parameters** <br>

- if not yet, Click Jupyter Notebook for visualizing's Left Panel Folder brower so that it back to folder work/kougarok.

<br>

- Click open file, `surfdata.txt`, like following: <br>

<img width="1034" alt="Screen Shot 2022-10-10 at 7 46 49 PM" src="https://user-images.githubusercontent.com/1952960/194975921-7dfb9270-0c23-4a3f-9a3f-ea66f86162e3.png">

<br>

<br>

***NOTE*** that `surfdata.txt` is an ASCII file converted from `surfdata.nc` which actually read by ELM, and editable in juypter notebook text editor. 

- Scrolling down the file `surfdata.txt` to `Line 27-35` (shown in shade), where are the header information of soil physical property `PCT_SAND`, `PCT_CLAY`, `ORGANIC`. Pay attention to their units and dimensions. <br>

<img width="1110" alt="Screen Shot 2022-08-31 at 11 18 03 PM" src="https://user-images.githubusercontent.com/1952960/187824883-f42699ed-2868-4511-bf50-bf92311baec6.png">

<br>

- Further Scrolling down to `Line 342 - 376`.

<img width="1113" alt="Screen Shot 2022-08-31 at 11 22 16 PM" src="https://user-images.githubusercontent.com/1952960/187827145-4ec16cff-b910-4968-af2e-9b7f1986d23d.png">

***NOTE*** that, 

(1) The 3 data blocks, for 3 properties respectively, have 10 values each. Those 10 values are for 10 soil layers (of one grid cell). 

(2) By default, the bottom depth (meters) of layers, from ground surface, are: 
```
1.7512817916255204E-002
4.5091787175931458E-002
9.0561820418344652E-002
0.16552923140455322
0.28912959650683373
0.49291214751726548
0.82889277396569816
1.3828311793343830
2.2961212109234443
3.8018819123227208     
```

<br>

- For an example, modify first layer value of `81.9990416468083` of the `ORGANIC`, 

<img width="1114" alt="Screen Shot 2022-08-31 at 11 38 39 PM" src="https://user-images.githubusercontent.com/1952960/187827312-fc940dce-a5c4-4355-9202-d9b1c8beb596.png">

<br>

To, `129.9990416468083`, a value nearly representing peat (130 kg m-3 at maximum in ELM). 

<img width="1110" alt="Screen Shot 2022-08-31 at 11 39 27 PM" src="https://user-images.githubusercontent.com/1952960/187827401-2bcfc2c5-b606-4997-bf68-b06cc5779169.png">


***NOTE*** that Jupyter Notebook text editor will automatically save this modified `surfdata.txt` file. For sure, you may click open menu `File` and chose `save text` to save your change(s).

***AND***, this modified `surfdata.txt` will be converted back to overwrite `surfdata.nc` when running OLMT example script in STEP 3 next.

<br>
<br>


**STEP 3. Re-Run the model of ***`1 year transient simulation`*** using OLMT** <br>


- In the Terminal for running ELM docker container, Type the following command, OR, copy/paste it, and hit enter/return. NOTE the command line is appended with one more option ` --case_prefix=MySoilOM` so that this demo won't erase any previous same-site simulations.

```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ serbinsh/ngeearctic_elm_containers:elm_v2-for-ngee_multiarch /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh --transient_years=1 --case_prefix=MySoilOM
```

<br>

OR, by pressing `UP-ARROW` key one time (to get the same command as used before), as following:

<br>

<img width="768" alt="Screen Shot 2022-10-10 at 9 19 11 PM" src="https://user-images.githubusercontent.com/1952960/194976349-875ad7cf-248a-49be-802a-e0038f63b695.png">

<br>

<br>

<br>

**STEP 4. Visualizing new ELM output variable, H2OSOI, TSOI, or others.** <br>

***NOTE*** this time is similar as **STEP 1**, but for new run case `MySoilOM_....`

- AFTER STEP 3 (re-run) finished, Click-open UPPER Tab `Plot_ELM_variable.ipynb` file again. And move starting cell to `[1]`.


- THEN, click that `restart the kernel & run all cells` button, ![image](https://user-images.githubusercontent.com/1952960/187474905-b5704c79-174c-4c1d-8467-00bb6a8e7ffd.png)
, it will run script in all-steps at once, and refresh simulation outputs to include the newly-finished one.

- Scrolling up/down to move your mouse pointer to cell of dropdown box `Choose Case Name`, click-Pickup `MySoilOM_....`, and Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`
<br>

<img width="1190" alt="Screen Shot 2022-10-10 at 9 25 46 PM" src="https://user-images.githubusercontent.com/1952960/194978451-8df87d26-1b9a-4b17-ba30-c7d0d4d1b57b.png">

<br>

<img width="1200" alt="Screen Shot 2022-10-10 at 9 38 54 PM" src="https://user-images.githubusercontent.com/1952960/194978618-221a472f-c64f-4133-bcc3-88c4e165ed41.png">

<br>


- Scrolling up/down to move your mouse pointer to cell of dropdown box `Choose Output File`, click-Pickup `ELM_output.nc`, and again Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`

<br>

- Scrolling up/down to move your mouse pointer to cell of dropdown box `Choose Variable Name`, by clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```H2OSOI```.  

- AND, then Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`. <br>

THEN, it will plot like following: <br>

<img width="1191" alt="Screen Shot 2022-10-10 at 9 39 46 PM" src="https://user-images.githubusercontent.com/1952960/194978853-2c4e7a28-1d31-4339-8913-cc79bd03d23a.png">
***YOU may notice*** what have changed, comparing to that in STEP 1, especially first layer (in blue line). 

<br>

<br>

<br>

***YOU may check other variable, such as `TSOI` (soil temperature by layers), simulated by ELM.***

<br>

<img width="1194" alt="Screen Shot 2022-10-10 at 9 40 36 PM" src="https://user-images.githubusercontent.com/1952960/194978981-0f9dd318-5033-4d6a-a4e4-c6af60be225b.png">

<br>

<br>

<br>

**REPEAT STEP 2 - 4, by changing those soil property values, either by tuning or by real field data, to obtain reasonably well soil moisture, matrical potential, or soil temperaure for site.** <br>

**FINALLY**, you may save modified `surfdata.nc` into your file systems (back to Docker Desktop App to do so)


<br>
<br>

### [Return to Home](https://github.com/TESTgroup-BNL/ngeearctic_elm_containers/wiki)