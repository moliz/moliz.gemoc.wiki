
<h1>Language Design & Model Execution with xMOF and GEMOC Studio</h1>

<p>
By Tobias Ortmayr and <a href="https://www.big.tuwien.ac.at/people/tmayerhofer/">Tanja Mayerhofer</a><br />
</p>

<h2>Introduction</h2>

<p>
This tutorial demonstrates how to use xMOF in GEMOC Studio for developing executable domain-specific modeling languages (xDSMLs) and executing models.
For this, it will show you how to make the predefined FSM language, a simple Ecore-based language for defining finite state machines, executable with xMOF, and how to execute and debug FSM models.
To achieve this, you will learn how to perform the following steps:
</p>

<p>
<ol>
<li>[[Setup GEMOC Studio with xMOF|Tutorial#1-setup-gemoc-studio-with-xmof]]</a></li>
<li>[[Import the (not yet executable) FSM language|Tutorial#2-import-the-fsm-language]]</a></li>
<li>[[Create an xMOF project for the FSM language|Tutorial#3-create-an-xmof-project]]</li>
<li>[[Define the execution semantics of the FSM language with xMOF|Tutorial#4-define-the-execution-semantics-of-fsm-with-xmof]]</li>
<li>[[Generate code for the FSM xMOF model|Tutorial#5-generate-code-for-an-xmof-model]]</li>
<li>[[Create an xDSML project for the FSM language|Tutorial#6-create-an-xdsml-project]]</li>
<li>[[Create an animator project for the FSM language|Tutorial#7-create-an-animator-project]]</li>
<li>[[Launch the modeling workbench for the FSM language|Tutorial#8-launch-the-modeling-workbench]]</li>
<li>[[Execute an FSM model|Tutorial#9-execute-an-fsm-model]]</li>
</ol>
</p>

<p>
The complete FSM example is also provided together with the xMOF component of GEMOC Studio.
In the end of the tutorial, you find instructions on [[how to install the example |Tutorial#getting-the-complete-example]].
</p>

<h2>
1. Setup GEMOC Studio with xMOF</h2>
For setting up GEMOC Studio, download the latest version of GEMOC Studio from <a href="http://gemoc.org/download.html">gemoc.org</a>. 
The download will deliver a compressed <i>zip</i> or <i>tar.gz</i> archive. 
Decompress this archive into a directory of your choice and ensure you have full read and execute permissions for this directory. 
Start GEMOC Studio by running <i>GemocStudio.exe</i> on Windows or <i>GemocStudio</i> on other platforms.
<br />
xMOF is provided as an additional component of GEMOC Studio.
To install it, open the menu <i>Help</i> and select <i>Install Additional GEMOC Components</i>. Select from the category <i>Alternative GEMOC based Engines</i> the component <i>GEMOC xMOF Engine</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-_Y_LtjMz1Rs/WOz9iLkTRqI/AAAAAAAAJpA/qvsJHGM_zSUuEzs6eh5gJfUqRuWMt88jQCLcB/s1600/GEMOC-Components-Discovery.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;">
<img border="0" height="320" src="https://1.bp.blogspot.com/-_Y_LtjMz1Rs/WOz9iLkTRqI/AAAAAAAAJpA/qvsJHGM_zSUuEzs6eh5gJfUqRuWMt88jQCLcB/s320/GEMOC-Components-Discovery.png" width="291" />
</a>
</div>
<br />
After selecting the component <i>GEMOC xMOF Engine</i>, hit the <i>Finish</i> button.
Confirm the <i>Install</i> and <i>Install Details</i> dialogs by hitting <i>Next</i>, read and accept the license agreement and hit <i>Finish</i>.
Confirm the warning about installing unsigned content and restart GEMOC Studio.

<h2>
2. Import the FSM Language</h2>
The FSM language is a simple language for defining finite state machines.
Its abstract syntax is defined by an Ecore model.
For graphically visualizing FSM models, a Sirius-based editor is also provided for the language.
<br />
We will see in this section how we can import the EMF projects implementing the FSM language and have a look inside these projects.
<br />
<h3>
Download the FSM Implementation Projects</h3>
The EMF projects implementing the FSM language can be downloaded as an archive file <i>fsa-tutorial.zip</i> from <a href="http://www.modelexecution.org/media/GEMOC-xMOF-tutorials/fsm-tutorial.zip">modelexecution.org</a>.
<br />
<h3>
Import the FSM Implementation Projects</h3>
For importing the downloaded projects, open the menu <i>File</i> and select <i>Import..</i>. 
In the opening <i>Import</i> wizard, select <i>General</i> / <i>Existing Projects into Workspace</i>.
Choose the downloaded archive file <i>fsa-tutorial.zip</i> under the option <i>Select archive file</i> and select all projects located in the directory <i>language_workbench</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-EosCa17ubBk/WOvKhJMYS8I/AAAAAAAACH8/WGfM2AXvxr4Ed5xD6FUP5H2z5f3iIbd0gCLcB/s1600/C1_1.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="395" src="https://3.bp.blogspot.com/-EosCa17ubBk/WOvKhJMYS8I/AAAAAAAACH8/WGfM2AXvxr4Ed5xD6FUP5H2z5f3iIbd0gCLcB/s400/C1_1.PNG" width="400" /></a></div>
<br />
<h3>
Abstract Syntax</h3>
FSM models are simple I/O state machines. 
The abstract syntax of the FSM language is defined by the Ecore model <i>fsm.ecore</i> located in the imported project <i>org.modelexecution.xmof.examples.fsm</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-2cIUtMAtcMk/WO0K25SnCCI/AAAAAAAAJpY/Q2-EEc8HLh4EGZaqWemY9STTFJ3o8LmogCPcB/s1600/FSM-metamodel.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="177" src="https://1.bp.blogspot.com/-2cIUtMAtcMk/WO0K25SnCCI/AAAAAAAAJpY/Q2-EEc8HLh4EGZaqWemY9STTFJ3o8LmogCPcB/s640/FSM-metamodel.png" width="448" /></a></div>
<br />
As you can see from the Ecore model, a <i>finite state machine (FSM)</i> is a set as of <i>states</i> and <i>transitions</i>. 
One state serves as <i>initial state</i>. 
Each transition has exactly one <i>source</i> state and exactly one <i>target</i> state.
In addition, each transition defines an <i>input</i> String and an <i>output</i> String. 
For each state, the inputs of outgoing transitions must be distinct to avoid non-deterministic state machines.
<br />
<h3>
Concrete Syntax</h3>
The graphical concrete syntax for visualizing FSM models is defined by the Sirius viewpoint specification model <i>fsm.odesign</i> contained by the imported project <i>org.modelexecution.xmof.examples.fsm.design</i>.
It depicts states as circles and transitions as edges with their <i>input</i> / <i>output</i> Strings as label. 

<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-di6dEIOhooE/WOvKhLeNBjI/AAAAAAAACH4/mFLVSTj3vdwSWEpdals_NOO8SHcdZLJ6ACEw/s1600/C1_3.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="224" src="https://4.bp.blogspot.com/-di6dEIOhooE/WOvKhLeNBjI/AAAAAAAACH4/mFLVSTj3vdwSWEpdals_NOO8SHcdZLJ6ACEw/s320/C1_3.PNG" width="148" /></a></div>
<br />
The example shows a simple finite state machine that accepts the input String “HELLO!” and produces the output String “WORLD!”.

<h2>
3. Create an xMOF Project</h2>
To make the FSM language executable, we have to first create a new xMOF project for the FSM language.
<br />
<!--
<p>
First, check that the current perspective is "xDSML" (top right of Eclipse frame). The perspective can be changed with the menu <i>Window</i> &gt; <i>Open Perspective</i> &gt; <i>Others</i>".
</p>
-->

To create a new xMOF project, open the menu <i>File</i> and select <i>New</i> &gt; <i>Other...</i>.
Select in the category <i>xMOF</i> the entry <i>xMOF Project</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-bMa6u64gmF0/WO0QzgBfl6I/AAAAAAAAJpk/-o4yUBP7P-oniaYcXQwIe_Nj1M1iQ4BlACLcB/s1600/New-xMOF-Project.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;">
<img border="0" height="321" src="https://1.bp.blogspot.com/-bMa6u64gmF0/WO0QzgBfl6I/AAAAAAAAJpk/-o4yUBP7P-oniaYcXQwIe_Nj1M1iQ4BlACLcB/s640/New-xMOF-Project.png" width="448" />
</a>
</div>
<br />
In the appearing dialog <i>New xMOF Project</i>, you have to provide the name of the xMOF project and the name of the executable language that is going to be developed.
<br />
For the FSM example, we chose the following names:
<br />
<ul>
<li>Project name: <i>org.modelexecution.xmof.examples.fsm.xmof.dynamic</i></li>
<li>Language name: <i>FSM</i></li>
</ul>
Confirm the input by hitting the <i>Next</i> button.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-AzO9xUx_0zU/WOvM5xFe85I/AAAAAAAACIc/0H6gCMpeSz86sl5ZxOUCOYJIS9jiUv0twCEw/s1600/C2_2.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;">
<img border="0" height="377" src="https://2.bp.blogspot.com/-AzO9xUx_0zU/WOvM5xFe85I/AAAAAAAACIc/0H6gCMpeSz86sl5ZxOUCOYJIS9jiUv0twCEw/s400/C2_2.PNG" width="400" />
</a>
</div>
<br />
On the next page <i>Ecore Metamodel File</i>, you have to select the Ecore model defining the abstract syntax of your language.
For this, click on <i>Browse Workspace</i>, unfold the project <i>org.modelexecution.xmof.examples.fsm</i> and its contained folder <i>model</i>, select the file <i>fsm.ecore</i> and hit <i>OK</i>.

<!--
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-SiDDiVrpO-I/WOvM5z7EZBI/AAAAAAAACIc/a09bq8058qwevYUkDL5hpgyGZrHPAoqswCEw/s1600/C2_3.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="377" src="https://4.bp.blogspot.com/-SiDDiVrpO-I/WOvM5z7EZBI/AAAAAAAACIc/a09bq8058qwevYUkDL5hpgyGZrHPAoqswCEw/s400/C2_3.PNG" width="400" /></a></div>
-->

The content of the Ecore model will then be displayed in the wizard page.
<br />
As last step you have to select the main class of your Ecore model.
This class will serve as entry point for the execution of FSM models.
Select the class <i>FSM</i> as main class and hit <i>Finish</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-ZHHp2cy0gxA/WOvM6Nb_knI/AAAAAAAACIc/RsEAIioQBTITbMjAwbifeu2NEcFY06HCQCEw/s1600/C2_4.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="377" src="https://2.bp.blogspot.com/-ZHHp2cy0gxA/WOvM6Nb_knI/AAAAAAAACIc/RsEAIioQBTITbMjAwbifeu2NEcFY06HCQCEw/s400/C2_4.PNG" width="400" /></a></div>
<br />
The wizard created for you the new xMOF project <i>org.modelexecution.xmof.examples.fsm.xmof.dynamic</i> containing a new xMOF model <i>fsm.xmof</i>.
This xMOF model provides configuration classes for all classes of the FSM Ecore model and will be used in the next step for defining the execution semantics of our FSM language. 
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/--pin4uGpYqk/WO0XNw-Z7_I/AAAAAAAAJp0/AhhbOieihQkG3xL1l81L0dGZRDKDJHkwgCLcB/s1600/xMOF-Model-initial.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;">
<img border="0" height="216" src="https://2.bp.blogspot.com/--pin4uGpYqk/WO0XNw-Z7_I/AAAAAAAAJp0/AhhbOieihQkG3xL1l81L0dGZRDKDJHkwgCLcB/s640/xMOF-Model-initial.PNG" width="448" />
</a>
</div>
<br />
<a href="https://www.blogger.com/null" name="xmofmodel"></a>

<br />
<h2>
4. Define the Execution Semantics of FSM with xMOF</h2>
In this step, we will define the execution semantics of the FSM language.
This is done in the created xMOF model <i>fsm.xmof</i>.
We will have to define the following components common to the execution semantics of xDSMLs:

<br />
<ol>
<li>Dynamic elements defining the runtime states of models</li>
<li>Input parameters accepted for the execution of models</li>
<li>Behavior of the model elements</li>
</ol>
<br />
Before we go into the details on how to define these elements for FSM, we will first have a look at the desired execution behavior of FSM models.
<br />
<h3>
Desired Execution Behavior</h3>
When executing an FSM model we want to process a sequence of input Strings and determine the output String produced by the finite state machine. 
For doing that, it is checked for each String in the input sequence whether one of the outgoing transitions of the currently active state can process it.
A transition can process a String when it is equal to the <i>input</i> String defined by the transition.
A finite state machine starts with the <i>initial state</i> as first active state.
If a transition can process the current input String, the transition is fired. 
When a transition is fired, the transition <i>output</i> String is added to the output String starting with an empty String, and the target state of the transition is set as the new active state.
<br />
<h3>
4.1. Define Dynamic Elements</h3>
To achieve the desired execution behavior we need a way to define the currently active state of a finite state machine as well as the output String of a state machine.
In addition, we also need to store information about the accepted input sequence of Strings. 
This is referred to as the <i>runtime state</i> of a finite state machine.
<br />
To define the runtime state of an FSM model, we therefore extend the configuration class <i>FSMConfiguration</i> with a reference <i>currentState</i> to the <i>State</i> class, and the multi-valued String attributes <i>producedSequence</i> and <i>acceptedSequence</i>.
Note that the property <i>unique</i> of the attributes <i>producedSequence</i> and <i>acceptedSequence</i> has to be set to <i>false</i> to allow duplicate elements in the sequences.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-OZAcapAQWlE/WOvo6pelttI/AAAAAAAACI0/RTmIDRWjPWshB3nqf9k7-rJxyGVnMVXLwCLcB/s1600/C3_1.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="250" src="https://1.bp.blogspot.com/-OZAcapAQWlE/WOvo6pelttI/AAAAAAAACI0/RTmIDRWjPWshB3nqf9k7-rJxyGVnMVXLwCLcB/s400/C3_1.PNG" width="400" /></a></div>
<br />
<h3>
4.2. Define Input Parameters</h3>
<h4>
Input Elements</h4>
The input processed by a finite state machine is an arbitrary sequence of input Strings.
To enable the user of the FSM language to define such an input String sequence, we introduce the class <i>Input</i> into the xMOF model owning the multi-valued String attribute <i>inputSeq</i>.
Note that the property <i>unique</i> of this attribute has to be set to <i>false</i> to allow duplicate elements in the sequence.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-VZGLsIIR-d4/WOvo6n7DOXI/AAAAAAAACI4/CKuYwEmXLpcDiMTdyZtsuuvrr1K-uX6VwCLcB/s1600/C3_2.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="297" src="https://4.bp.blogspot.com/-VZGLsIIR-d4/WOvo6n7DOXI/AAAAAAAACI4/CKuYwEmXLpcDiMTdyZtsuuvrr1K-uX6VwCLcB/s400/C3_2.PNG" width="400" /></a></div>
<br />
<h4>
Input Parameters</h4>
Finally, we have to define that an input String sequence, i.e., an instance of the newly defined class <i>Input</i>, has to be provided for executing an FSM model.
To do that, we have to add an input parameter to the <i>main</i> operation that was automatically added to the main class of our FSM language <i>FSMConfiguration</i>.
<br />
To add this input parameter right-click on the operation <i>main</i> and select <i>New Child</i> &gt; <i>DirectedParameter</i>. 
Change the name of the input parameter to <i>input</i> and set its type to <i>Input</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-BWsoYM-9nio/WO013wA0YrI/AAAAAAAAJqM/d_XnIEy7v5QxFngdBRYUTmJAgskHOf_HgCLcB/s1600/xMOF-Model-input.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="264" src="https://3.bp.blogspot.com/-BWsoYM-9nio/WO013wA0YrI/AAAAAAAAJqM/d_XnIEy7v5QxFngdBRYUTmJAgskHOf_HgCLcB/s400/xMOF-Model-input.PNG" width="400" /></a></div>
<br />
<h3>
4.3. Define Behavior</h3>
To define the above described execution behavior of finite state machines, we have to define four operations and their behavior:

<br />
<ol>
<li>The <i>main</i> operation of the configuration class <i>FSMConfiguration</i> serving as entry point of the execution.</li>
<li>The <i>run</i> operation of the configuration class <i>FSMConfiguration</i> defining the behavior of finite state machines.</li>
<li>The <i>process</i> operation of the configuration class <i>StateConfiguration</i> defining the behavior of a state when processing an input String.</li>
<li>The <i>fire</i> operation of the configuration class <i>TransitionConfiguration</i> defining the behavior of a transition when firing.</li>
</ol>
<br />
<h4>
Add Operations</h4>
To add a new operation, right-click on the respective configuration class and select <i>New Child</i> &gt; <i>BehavioredEOperation</i>.
Set the name accordingly and add appropriate parameters.
<br />
<!--
<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-pqPC9h0df3o/WOvo62yCbII/AAAAAAAACI8/Xz-5WXeBBqsMSnjx_jS2l4ZJjDIgbNtZgCLcB/s1600/C3_3.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="232" src="https://2.bp.blogspot.com/-pqPC9h0df3o/WOvo62yCbII/AAAAAAAACI8/Xz-5WXeBBqsMSnjx_jS2l4ZJjDIgbNtZgCLcB/s400/C3_3.PNG" width="400" /></a></div>
</p>
-->

<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-FWcg-Tp5L_A/WOvo65D9mdI/AAAAAAAACJA/Visbw7gxEVU755kM6Ali5hDLWOjDcf1WQCLcB/s1600/C3_4.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="291" src="https://1.bp.blogspot.com/-FWcg-Tp5L_A/WOvo65D9mdI/AAAAAAAACJA/Visbw7gxEVU755kM6Ali5hDLWOjDcf1WQCLcB/s400/C3_4.PNG" width="400" /></a></div>
<br />
<h4>
Create Activities</h4>
With xMOF, the behavior of operations is defined with UML activities.
To create the activity defining the behavior of an operation, simply double-click on the operation.
The activity will be created and initialized with parameters corresponding to the parameters defined for the respective operation.
For instance, by double-clicking on the <i>main</i> operation, an activity named  <i>main_FSMConfiguration</i> is created. 
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-x1PjbvPYnHY/WOvo7TThKLI/AAAAAAAACJM/DKnSs9eqkEgBabVmEV0DoRVMErVD3VzvACEw/s1600/C3_6.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="347" src="https://3.bp.blogspot.com/-x1PjbvPYnHY/WOvo7TThKLI/AAAAAAAACJM/DKnSs9eqkEgBabVmEV0DoRVMErVD3VzvACEw/s400/C3_6.PNG" width="400" /></a></div>
<br />
<h4>
Define Behavior of Activities</h4>
Now we can define the behavior of the created activities.
Double-clicking on an activity or operation will initialize and open the corresponding activity diagram.
We will start with the <i>main</i> operation.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-5D1WIfFuNbA/WOvs5x35dbI/AAAAAAAACJc/ptAlCpTr2zsC12IEQHYt0LTm4Q6FKNrqgCLcB/s1600/C3_AM_1.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="215" src="https://1.bp.blogspot.com/-5D1WIfFuNbA/WOvs5x35dbI/AAAAAAAACJc/ptAlCpTr2zsC12IEQHYt0LTm4Q6FKNrqgCLcB/s400/C3_AM_1.PNG" width="400" /></a></div>
<br />
The palette on the right provides tools for the creation of activity nodes and activity edges.
xMOF is based on the UML action language. 
Detailed descriptions of action types and other UML node types can be found in the <a href="http://www.omg.org/spec/UML/2.5/">UML specification</a>.
<br />
The modeling of the <i>main</i> activity is covered in detail in this tutorial. 
For the other activities only the final activity diagrams are shown.
Information on [[how to install the complete example |Tutorial#getting-the-complete-example]] is given in the end of the tutorial.
<br />
<h4>
<i>main</i> Activity</h4>
The <i>main</i> activity has to first set the initial state of the finite state machine as currently active state and then to process the provided input by calling the operation <i>run</i>.
Finally, it has to provide the output sequence produced by the <i>run</i> operation as output of the finite state machine.
<br />
For doing this, we first need to add a <i>Read Self Action</i> named <i>read fsm</i> to the activity.
This action will retrieve the executing <i>FSM</i> element.
Select the <i>Read Self Action</i> element in the tool palette and click on the diagram.
In the appearing dialog, enter the name <i>read fsm</i> and click <i>OK</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-K13dXv12IFY/WOvs6G92rZI/AAAAAAAACJg/ZVPyAS3rzPUNLtM-psUxSsVq3qalcU9oACLcB/s1600/C3_AM_2.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="215" src="https://1.bp.blogspot.com/-K13dXv12IFY/WOvs6G92rZI/AAAAAAAACJg/ZVPyAS3rzPUNLtM-psUxSsVq3qalcU9oACLcB/s400/C3_AM_2.PNG" width="400" /></a></div>
<br />
In the same fashion, we create the remaining needed actions.
To access the initial state of an FSM, we define a <i>Read Structural Feature Action</i> called <i>read initialState</i> and set its property <i>Structural feature</i> to <i>initialState</i>.
To set the retrieved state as currently active state, we furthermore create an <i>Add Structural Feature Value Action</i> named <i>set currentState</i> and set its property <i>Structural feature</i> to <i>currentState</i>.
To call the operation <i>run</i>, we define a <i>Call Operation Action</i> named <i>call run</i> and set its property <i>Operation</i> to <i>run</i>.
Furthermore, to pass the executing FSM element on to these actions, we create a <i>Fork Node</i>.
<br />
Use the properties view to set the properties <i>Structural feature</i> and <i>Operation</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-o-ja1jKJAKo/WOvs54dES9I/AAAAAAAACJY/TqFODdRYSY4x-7V4OQJMy255k41hjh5RACLcB/s1600/C3_AM4.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="250" src="https://3.bp.blogspot.com/-o-ja1jKJAKo/WOvs54dES9I/AAAAAAAACJY/TqFODdRYSY4x-7V4OQJMy255k41hjh5RACLcB/s400/C3_AM4.PNG" width="400" /></a></div>
<br />
Now we can connect the created activity nodes with object flows and control flows.
To add a new flow, select the required flow type in the tool palette and then click on the nodes you want to connect. 
<br />
To pass along the executing FSM element, we need to connect the output of the <i>read fsm</i> action with the created fork node and the fork node with the <i>target</i> and <i>object</i> inputs of the actions <i>call run</i>, <i>read initialState</i>, and <i>set currentState</i>.
Furthermore, the initial state retrieved by the <i>read initialState</i> action has to be provided to the <i>value</i> input of the <i>set currentState</i> action.
Finally, the provided <i>input</i> parameter value has to be passed on to the <i>run</i> operation.
All of these flows are object flows.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-CeYVTbZ1Yqc/WOvuerpRXBI/AAAAAAAACJ0/zYG303At2P4FYCSRAKsZ6wfmPKyMJhsQgCLcB/s1600/C3_AM6.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="250" src="https://4.bp.blogspot.com/-CeYVTbZ1Yqc/WOvuerpRXBI/AAAAAAAACJ0/zYG303At2P4FYCSRAKsZ6wfmPKyMJhsQgCLcB/s400/C3_AM6.PNG" width="400" /></a></div>
<br />
However, these object flows cannot ensure that the <i>run</i> operation is invoked only after the currently active state has been set to the initial state of the finite state machine.
Thus, we also need to define an additional control flow from the <i>set currentState</i> action to the <i>call run</i> action.
<br />
The final <i>main</i> activity looks as follows:
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-5hXw9mlsnPU/WOvuuUEwEBI/AAAAAAAACJ8/-ZB0RNLtbIU_Lnj68fQA0fXRILgWfHtrwCLcB/s1600/main.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="162" src="https://2.bp.blogspot.com/-5hXw9mlsnPU/WOvuuUEwEBI/AAAAAAAACJ8/-ZB0RNLtbIU_Lnj68fQA0fXRILgWfHtrwCLcB/s400/main.png" width="400" /></a></div>
<br />
<h4>
<i>run</i> Activity</h4>
The <i>run</i> activity reads the input String sequence provided by the input parameter value and then processes each element in the input String sequence by calling the <i>process</i> operation of the current state.
The iteration over the input String sequence can be defined with an <i>Expansion Region</i>.
The activity nodes contained by the expansion region are executed for each element of the provided input String sequence. 
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-F0TxqDUQuW0/WOvuurQBw4I/AAAAAAAACKE/vTcUFGLo7GAGmHcs9XmIsb_JuuttKYbhwCLcB/s1600/run.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="228" src="https://2.bp.blogspot.com/-F0TxqDUQuW0/WOvuurQBw4I/AAAAAAAACKE/vTcUFGLo7GAGmHcs9XmIsb_JuuttKYbhwCLcB/s400/run.png" width="400" /></a></div>
<br />
<h4>
<i>process</i> Activity</h4>
The <i>process</i> activity determines for the current state whether one of its outgoing transitions can process the currently processed input String, i.e., whether one of its outgoing transitions defined the String as processable <i>input</i>.
If such a transition is found, this transition is fired by calling its <i>fire</i> operation.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-Czf8_V1zjUA/WOvuudaT6iI/AAAAAAAACKA/helkkyGqmp0bKi2ijQ711V2vOMM5HwkQgCLcB/s1600/process.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="151" src="https://3.bp.blogspot.com/-Czf8_V1zjUA/WOvuudaT6iI/AAAAAAAACKA/helkkyGqmp0bKi2ijQ711V2vOMM5HwkQgCLcB/s400/process.png" width="400" /></a></div>
<br />
Note that for the outgoing control flow of the decision node, a guard has to be defined. 
This has to be done in the tree editor.
Switch to the tree editor by clicking on the <i>Selection</i> tab shown in the bottom left corner of the editor.
Right-click on the object flow and select <i>New Child</i> &gt; <i>Guard Literal Boolean</i>. 
Then set its <i>Value</i> property to <i>true</i> using the properties view.
<br />
<h4>
<i>fire</i> Activity</h4>
The <i>fire</i> activity of a transition has to perform the following tasks:
It has to set the target state of the transition as the new current state of the FSM, add the output of the transition to the produced String sequence, and add the processed input String to the accepted String sequence.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-AParB9PztMs/WOvuuQk2FaI/AAAAAAAACJ4/XnxoAkWIJXgX-oeWXPaZsECZVqnJa_wNQCLcB/s1600/fire.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="252" src="https://4.bp.blogspot.com/-AParB9PztMs/WOvuuQk2FaI/AAAAAAAACJ4/XnxoAkWIJXgX-oeWXPaZsECZVqnJa_wNQCLcB/s400/fire.png" width="400" /></a></div>
<br />
<!--
<span style="color: red;">
<h3>
Add Step Annotations</h3>
<p>
To enable debugging of FSM models the xMOF model has to be complemented with Step-annotations.
TODO: Complete after UI-action for adding Steps is done.
</p>
</span>
-->



<br />
<h2>
5. Generate Code for an xMOF Model</h2>
After the xMOF model has been completely defined, we have to generate Java code for it.
To do this, right-click in the project explorer on the xMOF project <i>org.modelexecution.xmof.examples.fsm.xmof.dynamic</i> and select <i>xMOF</i> &gt; <i>Generate Code</i>.
The Java code is generated in the <i>src</i> foder of the xMOF project.
<br />
Please note that the Java code has to be re-generated whenever the xMOF model is updated.
<br />
<a href="https://www.blogger.com/null" name="xdsmlproject"></a>

<br />
<h2>
6. Create an xDSML Project</h2>
As a next step, we have to create a GEMOC xDSML project for the FSM language that identifies the FSM language as executable language.
The GEMOC xDSML project can be automatically generated for an xMOF project.
For this, right-click in the project explorer on the xMOF project <i>org.modelexecution.xmof.examples.fsm.xmof.dynamic</i> and select <i>xMOF</i> &gt; <i>Generate xDSML Project</i>.
<br />
The generation of the Java code an the xDSML project can be also achieved in one step by right-clicking in the project explorer on the xMOF project <i>org.modelexecution.xmof.examples.fsm.xmof.dynamic</i> and selecting <i>xMOF</i> &gt; <i>Generate All</i>.
<br />
<!--
<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-kL12OJ3bXZM/WOvx4g6WirI/AAAAAAAACKQ/JCyahDuoR5AA4bR4cePBqvvCd8r8t4YhwCLcB/s1600/GenerateAll.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="162" src="https://1.bp.blogspot.com/-kL12OJ3bXZM/WOvx4g6WirI/AAAAAAAACKQ/JCyahDuoR5AA4bR4cePBqvvCd8r8t4YhwCLcB/s400/GenerateAll.PNG" width="400" /></a></div>
</p>
-->




<br />
<h2>
7. Create an Animator Project</h2>
After completing the previous steps, you can already execute FSM models. 
If you are not interested in animating executing FSM models, you can skip this step and proceed with 
[[Step 8|Tutorial#8-launch-the-modeling-workbench]].
<br />
<h3>
Desired Animation</h3>
During the execution of an FSM model, we want to visualize:

<br />
<ul>
<li>The currently active state in red color</li>
<li>The String sequence that the FSM has accepted so far</li>
<li>The String sequence that the FSM has produced so far</li>
</ul>

<h3>Add Animation Layer</h3>
<p>
To implement the desired animation, we first need to add an animation layer and corresponding animation service classes to the Sirius viewpoint specification model.
For this, open the Sirius viewpoint specification model of the FSM language <i>fsm.odesign</i> located in the project <i>org.modelexecution.xmof.examples.fsm.design</i> in the folder <i>description</i>.
Right-click on the <i>FSMDiagram</i> element and select <i>xMOF</i> &gt; <i>Add Animation Layer</i>.
This adds a dedicated layer called <i>Animation</i> to the diagram and initializes the <i>FsmdiagramAnimationServices</i> class.
</p>

<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-3nUL-sZN1s0/WOvzZS-6KaI/AAAAAAAACKc/x5hPn4sC4ec5F4Fot8LlKWnXznimwqaWwCLcB/s1600/Animator_AddLayer.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="173" src="https://3.bp.blogspot.com/-3nUL-sZN1s0/WOvzZS-6KaI/AAAAAAAACKc/x5hPn4sC4ec5F4Fot8LlKWnXznimwqaWwCLcB/s400/Animator_AddLayer.PNG" width="400" /></a></div>
</p>

<h3>Extend Animation Service Class</h3>
<p>
To display the produced and accepted String sequences we need simple methods that concatenate all elements of the sequence to one single String. 
In addition, the order needs to be reversed as the elements are added in last-in/first-out order during execution.
<br />
For this, we extend the class <i>FsmdiagramAnimationServices</i> with two simple service methods as shown below:
</p>

<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-hFX-qXZLMj8/WO1NoDL7luI/AAAAAAAAJqc/I73jUm41brAcmnlaH0fudA74ddDChWMEACLcB/s1600/ServiceExtension.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="375" src="https://3.bp.blogspot.com/-hFX-qXZLMj8/WO1NoDL7luI/AAAAAAAAJqc/I73jUm41brAcmnlaH0fudA74ddDChWMEACLcB/s400/ServiceExtension.PNG" width="400" /></a></div>
</p>

<p>
Note that after adding the methods you may get some import errors which can be easily resolved with the Eclipse Quickfix feature.
</p>

<h3>Extend Animation Layer to Highlight the Current State</h3>
<p>
To display the currently active state in red color, we can use a style customization. 
In the Sirius specification editor navigate to the <i>Animation</i> layer. 
Then right-click on <i>Style customizations</i> and select <i>New Customization</i> &gt; <i>Style Customization</i>. 
As predicate expression for this customization define <i>[self.containingFSM.oclAsType(fsmConfiguration::FSMConfiguration).currentState=self/]</i>.
</p>

<p>
Then right-click on the the style customization and select <i>New Customization</i> &gt; <i>Property Customization (by selection)</i> and set the property values as follows:
</p>

<p>
<ul>
<li>Applied On: 
   <ul>
   <li><i>fsm &gt; fsm &gt; FSMDiagram &gt; Default &gt; FSM &gt; State &gt; Conditional Style [self.containingFSM.initialState=self/] &gt; Ellipse blue<i></li>
   <li><i>fsm &gt; fsm &gt; FSMDiagram &gt; Default &gt; FSM &gt; State &gt; Ellipse gray</i></li>
   </ul>
</li>
<li>Property Name: <i>color</i></li>
<li>Value Selection: <i>red</i></li>
</ul> 
</p>

<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-2eLGoZLF6Do/WOv1GBD967I/AAAAAAAACKs/arsvYwelXg4s5gnqF24X6SWv365sdy7SgCLcB/s1600/StyleCustomization.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="290" src="https://2.bp.blogspot.com/-2eLGoZLF6Do/WOv1GBD967I/AAAAAAAACKs/arsvYwelXg4s5gnqF24X6SWv365sdy7SgCLcB/s400/StyleCustomization.PNG" width="400" /></a></div>
</p>

<h3>Extend Animation Layer to Display Information on the Accepted and Produced String Sequences</h3>

<p>
To display the accepted and produced Strings, we create a container mapping called <i>ExecutionInfo</i> in the <i>Animation</i> layer with two sub nodes.
For this, right-click on the <i>Animation</i> layer and select <i>New Diagram Element</i> &gt; <i>Container</i>.
Set the following properties for the new <i>Container</i> element:
</p>

<p>
<ul>
<li>Id: <i>ExecutionInfo</i></li>
<li>Domain Class: <i>fsm.FSM</i></li>
<li>Semantic Candidate Expression: <i>[self/]</i></li>
<li>Children Presentation: <i>List</i></li>
</ul>
</p>

<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-KIdVgJYvsa8/WOv2AOvAIcI/AAAAAAAACK0/h2F1PnPxOPM28hLwt52ZH09dYCTP02aUwCLcB/s1600/executionInfo.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="286" src="https://2.bp.blogspot.com/-KIdVgJYvsa8/WOv2AOvAIcI/AAAAAAAACK0/h2F1PnPxOPM28hLwt52ZH09dYCTP02aUwCLcB/s400/executionInfo.PNG" width="400" /></a></div>
</p>

<p>
Add a <i>Gradient</i> style to the <i>Container</i> element by right-clicking on the <i>ExecutionInfo</i> element and selecting <i>New Style</i> &gt; <i>Gradient</i>.
Set the following properties:
</p>

<p>
<ul>
<li>Show Icon: <i>false</i> (not checked)</li>
<li>Label Expression: <i>[self.name+ 'execution status:'/]</i></li>
</ul>
</p>

<p>
Now we add two sub nodes to the <i>ExecutionInfo</i> container element for displaying the accepted and produced Strings.
For creating each one, right-click on the <i>ExecutionInfo</i> element and select <i>New Diagram Element</i> &gt; <i>Sub Node</i>.
Set the following properties:
</p>

<p>
<ul>
<li>Sub node for accepted String:
  <ul>
  <li>Id: <i>AcceptedString</i></li>
  <li>Domain Class: <i>fsm.FSM</i></li>
  <li>Semantic Candidate Expression: <i>[self/]</i></li>
  </ul>
</li>
<li>Sub node for produced String:
  <ul>
  <li>Id: <i>ProducedString</i></li>
  <li>Domain Class: <i>fsm.FSM</i></li>
  <li>Semantic Candidate Expression: <i>[self/]</i></li>
  </ul>
</li>
</ul>
</p>

<p>
Add to both sub node a <i>Basic Shape</i> style by right-clicking on them and selecting <i>New Style</i> &gt; <i>Basic Shape</i>.
Set the following properties of the created <i>Basic Shape</i> styles:
</p>

<p>
<ul>
<li>Basic shape style of sub node for accepted String:
  <ul>
  <li>Show Icon: <i>false</i> (not checked)</li>
  <li>Label Expression: <i>['Accepted String: '+self.getAcceptedString()/]</i></li>
  </ul>
</li>
<li>Basic shape style of sub node for produced String:
  <ul>
  <li>Show Icon: <i>false</i> (not checked)</li>
  <li>Label Expression: <i>['Produced String: '+self.getProducedString()/]</i></li>
  </ul>
</li>
</ul>
</p>

<p>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-O9NfmR1CLPE/WOv2Zlhb7AI/AAAAAAAACK4/L6OL-5NJ8Mco0SZNC90y6y4uTwI5EXb7QCLcB/s1600/lable.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="175" src="https://2.bp.blogspot.com/-O9NfmR1CLPE/WOv2Zlhb7AI/AAAAAAAACK4/L6OL-5NJ8Mco0SZNC90y6y4uTwI5EXb7QCLcB/s400/lable.PNG" width="400" /></a></div>
</p>

<h2>
8. Launch the Modeling Workbench</h2>
Now we have completely implemented the executable FSM language (and a corresponding animator if you have followed Step 7), and are ready to execute and debug FSM models.
For this, we start the FSM modeling workbench.
Expand the <i>Run</i> control in the menu bar and select <i>Run Configurations...</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://4.bp.blogspot.com/-fgbyMsdJxHk/WOv3yoNRS-I/AAAAAAAACLE/noBLe7T2uUAcUCW02bYzxzGsorqTbJ5DACLcB/s1600/runconf.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="126" src="https://4.bp.blogspot.com/-fgbyMsdJxHk/WOv3yoNRS-I/AAAAAAAACLE/noBLe7T2uUAcUCW02bYzxzGsorqTbJ5DACLcB/s1600/runconf.PNG" width="200" /></a></div>
<br />
Double-click on <i>Eclipse Application</i>, change the name to <i>FSM Modeling Workbench</i>, and click on <i>Run</i> to start the FSM modeling workbench.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-uCthJeYa_es/WOv4B6OawxI/AAAAAAAACLI/5vx165-6Yvoi6h0sYemdu7J_4ljXi8eXwCLcB/s1600/Workbench_Det.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="238" src="https://3.bp.blogspot.com/-uCthJeYa_es/WOv4B6OawxI/AAAAAAAACLI/5vx165-6Yvoi6h0sYemdu7J_4ljXi8eXwCLcB/s400/Workbench_Det.PNG" width="400" /></a></div>
<br />
Import the project <i>org.modelexecution.xmof.examples.fsm.samplemodels</i> from the folder <i>modeling_workbench</i> of the downloaded archive file <i>fsm-tutorial.zip</i> into the modeling workbench.
For this, open the menu <i>File</i>, select <i>Import...</i> &gt; <i>General</i> / <i>Existing Projects into Workspace</i>, browse to the archive file, select the sample model project, and hit <i>Finish</i>.
<br />
The imported project contains the introduced <i>Hello World</i> example and another example defining a finite state machine for traffic lights.
To open an example model make sure that you are in the <i>Modeling</i> perspective. 
The perspective can be changed with the menu <i>Window</i> &gt; <i>Perspective</i> &gt; <i>Open Perspective</i> &gt; <i>Others</i>.
Select <i>Modeling</i> and hit <i>OK</i>.
<br />
Open the Hello World example by double-clicking on the <i>HelloWorld.aird</i> file.
Then, expand the aird file until the <i>FSMDiagram</i> appears.
Open it by double-clicking.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://3.bp.blogspot.com/-vM84S7T1_1E/WOv42GsUu8I/AAAAAAAACLQ/u9m_q-6RmUQzgF3c-NURhz-aYU4sLXrZACLcB/s1600/DisplayExample.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="208" src="https://3.bp.blogspot.com/-vM84S7T1_1E/WOv42GsUu8I/AAAAAAAACLQ/u9m_q-6RmUQzgF3c-NURhz-aYU4sLXrZACLcB/s400/DisplayExample.PNG" width="400" /></a></div>
<br />


<br />
<h2>
9. Execute an FSM Model</h2>
<!--
<span style="color: red;">
<h3>
Create Input Parameter Values</h3>
<p>
TODO: Add section. Complete after wizard is fixed (how to use from the model workbench?)
</p>
</span>
-->

To execute the Hello World finite state machine, expand the <i>Debug</i> control in the menu bar and select <i>Debug Configurations...</i>
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-llR69vF7A3A/WOv5JHgVfdI/AAAAAAAACLU/jwKMHNPSa0AdP61_caYuI9xYZiq4LS3-gCLcB/s1600/debug%2Bconf.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="126" src="https://2.bp.blogspot.com/-llR69vF7A3A/WOv5JHgVfdI/AAAAAAAACLU/jwKMHNPSa0AdP61_caYuI9xYZiq4LS3-gCLcB/s200/debug%2Bconf.PNG" width="200" />
</a>
</div>
Double-click on <i>xMOF Executable Model</i>.
Change the  name of the new configuration to <i>HelloWorld</i>.
Select <i>HelloWorld.fsm</i> as the model to execute and <i>HelloWorld.parameters1.xmi</i> as the initialization model.
Select the melange language <i>org.modelexecution.xmof.examples.fsm.Fsm</i> and the animator <i>HelloWorld.aird</i>.
Make sure to check the box <i>Break at start</i>.
Finally, click on <i>Debug</i>.
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://2.bp.blogspot.com/-YlUP5cLiPQw/WOwXjCC0PAI/AAAAAAAACLo/rMN3bjtnm7UqyCMnJG3aP4OpIKZ6UZimgCLcB/s1600/HellW-Debug.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="295" src="https://2.bp.blogspot.com/-YlUP5cLiPQw/WOwXjCC0PAI/AAAAAAAACLo/rMN3bjtnm7UqyCMnJG3aP4OpIKZ6UZimgCLcB/s400/HellW-Debug.PNG" width="400" /></a></div>
<br />
The Hello World FSM model now starts executing.
After the execution engine has been started, a dialog <i>Confirm Perspective Switch</i> will appear. 
Click on <i>Yes</i> and the debugging perspective will be opened.
<br />
Interact with the debugging model using the usual Eclipse debug commands.
Use the control <i>Step Into</i> from the menu bar to execute the Hello World model step-by-step.
The model will be animated showing the currently active state, the processed input Strings and the produced output Strings.
The <i>Debug</i> view shows the next execution step to be performed and the <i>Variables</i> view shows the current values of the different model elements.
<br />
Below you can see the animation of the model after stepping six times. 
<br />
<br />
<div class="separator" style="clear: both; text-align: center;">
<a href="https://1.bp.blogspot.com/-_sfd6_0O58A/WOwZuTwc0SI/AAAAAAAACL0/N8xfktZ-mJchHVe_2SanoXUziJCgni7ZwCLcB/s1600/DebugExe.PNG" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" height="222" src="https://1.bp.blogspot.com/-_sfd6_0O58A/WOwZuTwc0SI/AAAAAAAACL0/N8xfktZ-mJchHVe_2SanoXUziJCgni7ZwCLcB/s400/DebugExe.PNG" width="400" /></a></div>
<br />
Congratulations! You have defined your first xDSML with xMOF.
<br />
<a href="https://www.blogger.com/null" name="downloadexample"></a>

<br />
<h2>
Getting the Complete Example</h2>
The complete FSM example is delivered with the xMOF component of GEMOC Studio. 
To install it open the <i>File</i> menu, select <i>New</i> &gt; <i>Other...</i> &gt; <i>Examples</i> / <i>xMOF Language Examples</i> / <i>xMOF FSM Language</i>, and hit <i>Finish</i>.
All projects implementing the FSM language will be imported in your language workbench.
<br />
In the same way you can also import the sample model project in the modeling workbench.
Open the <i>File</i> menu, select <i>New</i> &gt; <i>Other...</i> &gt; <i>Examples</i> / <i>xMOF Modeling Examples</i> / <i>Model Example for xMOF FSM Language</i>, and hit <i>Finish</i>.