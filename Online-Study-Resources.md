Request the login info from Mick to access the lab's [mTurk requester](https://www.mturk.com/) account, the [developer Sandbox](https://requester.mturk.com/developer/sandbox) account, & the [Amazon Web Services](https://aws.amazon.com/s3/) (S3) account.

Tutorials:

[mTurk tutorial](https://bradylab.ucsd.edu/ttt/) by the Brady Lab

[mTurk guide](https://docs.google.com/document/d/17HgAWTeI6qZl8vzXzXXjQFKFTDcrR_ggbuP0eYqK2EE/edit) by Martin Hebart

-----

Prolific:
https://www.prolific.co

On top of improved data quality, there are lots of "quality of life" improvements over mturk, such as
* A much simpler interface
* The ability to message anyone who starts your study
* The ability to bonus or approve anyone who starts your study (no more compensation HITs!)
* Lower fees than mturk (unless you used batching, and assuming no currency exchange fees)
* It keeps track of actual pay per hour as participants finish
* The study completion percentage updates more quickly
* A status indicator for each participant (finished, in progress or cancelled)
* An estimate of the size of the eligible participant pool given your qualifications/restrictions

code for getting subject info:
```
// object that holds all the data for your experiment
const data = {};
// store Prolific info in data
let urlParams = new URLSearchParams(window.location.search);
data.prolific_PID = urlParams.get("PROLIFIC_PID");
data.study_ID = urlParams.get("STUDY_ID");
data.session_ID = urlParams.get("SESSION_ID");
```

In Prolific, you redirect subjects to a study-specific website where they can tell Prolific they’ve completed the study.

-----

Code for interfacing with Prolific:

```
<html>
    
<!--
    To redirect subjects back to Prolific once they’re done with the study:
​
    At the end of your html code, have something like this:
-->
​
    <div id="doneText">
        <p>All done! Thank you!<br><br>Your browser should automatically redirect you to Prolific's webpage where you will be given a completion code. 
​
        <!--Here you can display a countdown before subjects are automatically redirected back to Prolific. You don't need this, but it's nice :) -->
        Redirecting in <span id = countDown><b></b></span> seconds. 
            
​
        If you're not automatically redirected in a few seconds, please copy and paste this address on your web browser: 
        
        <!--here you will insert with javascript the URL provided by Prolific-->
        <b><span id = urlProlific></span></b> 
​
        </p>
    </div>
    
</html>
​
<!--In your javascript code, have something like this. First, add the url provided by Prolific every time you set up a new study. It’s study-specific, and although I’m not sure what subjects need to do after they click on it, it’s basically the equivalent of “submitting the HIT” in mTurk. (In other words, they tell Prolific that they’ve finished the study so that they can get paid):-->
​
<script>
​
    var urlProlific = "https://app.prolific.co/submissions/complete?cc=417060E0"; // this is the URL they gave me for my study, definitely do not use *this* url  
    var finalCountDownClock = 5; //starts the countdown clock at 5 seconds        
    
    //after subjects finish all their trials, bring up #doneText. This is how I do it but of course there’s room for variation. When they finish, I call the doneExperiment() function.
​
    function doneExperiment() {		
        
        $('#main').hide(); // hides the div with the experimental trials	    
        
        var expData = [trials, expInfo]; // creates an array with the trials and some other information I collected about the experiment (e.g. their browser, screen size, time they took to do the experiment, etc.)
        
        $.post("log_trials_prolific.py", {
            prolificPID: expInfo.prolificPID,			
            expData: JSON.stringify(expData)
        });  // This is Pat’s way. These lines of code executes the .py file that saves the data to the server. Note that the .py file has to be on the server too and the folder where the data is saved to has to have writing and execute privileges (755 permission). 
                
        $('#urlProlific').text(urlProlific); // add’s the URL website to the #doneText div so that they can copy and paste it in their browser just in case the automatic redirection fails
        $('#countDown').text((finalCountDownClock).toString()); // start the countdown clock
        $('#doneText').show(); // actually present the text
        
        redirectTimer = setInterval(countDown, 1000); // calls the function that starts a countdown to let subjects know they are going to be redirected back to Prolific to their completion page
    }
​
    function countDown () {
                
        finalCountDownClock--;
        
        if (finalCountDownClock == 0) {
            clearInterval(redirectTimer); // it stops the countdown when it hits 0
            window.location = urlProlific; // redirects the participant to Prolific’s page. If you don't think you need to have a landing page or a countdown, this is literally the only thing you need to run after saving your data. 
        } else {   
            $('#countDown').text((finalCountDownClock).toString());            
        }
</script>
​
<!--Something we do in mTurk and I think it's worth keep doing, is to save the Participant's ID. Prolific allows you to also save the study_ID and a subject-specific session ID. You have to activate this on the setup page of your study (it's pretty obvious, maybe under an advance tab, so hard to miss, but it's not activated by default. Here's a function you have to run at some point that allows you to save Participant ID, Study ID and Session ID into a variable that you'd need to then make sure is part of what's saved with the .py script. I wrote it too quickly and I'm sure y'all can make it more elegant, but this one works. This is the format of the URL that participants are direct too from Prolific: the address before the question mark is the one I provided for a particular study, and the rest it's automatically added by them if you activate the feature (this is the template, real info from the participant would be populated when you run the actual study): https://www.jm.perceptionresearch.org/absences/absences_object_advantage_v0.9_prolific.html?PROLIFIC_PID=%7B%7B%PROLIFIC_PID%%7D%7D&STUDY_ID=%7B%7B%STUDY_ID%%7D%7D&SESSION_ID=%7B%7B%SESSION_ID%%7D%7D
​
The function parses this info and returns it in three variables when called. -->
​
<script>
function getProlificInfo() {
    var paramstr = window.location.search.substring(1);
    var parampairs = paramstr.split("&");
    var prolificPID;		
    var studyID;		
    var sessionID;		
    var pair = []
    for (i in parampairs) {
        pair[i] = parampairs[i].split("=");
    }
    
    try {       
​
        if (pair[0][0] == "PROLIFIC_PID") {
            prolificPID = pair[0][1];
        } else {
            prolificPID = "prolificPID_NULL";    
        }
        
    } catch(e){
        
        prolificPID = "prolificPID_NULL";
        
    }
    
    try {       
​
        if (pair[1][0] == "STUDY_ID") {
            studyID = pair[1][1];
        } else {
            studyID = "studyID_NULL";
        }
        
    } catch(e){
        
        studyID = "studyID_NULL";
        
    }
    
    try {       
​
        if (pair[2][0] == "SESSION_ID") {
            sessionID = pair[2][1];
        } else {
            sessionID = "sessionID_NULL";
        }
        
    } catch(e){
        
        sessionID = "sessionID_NULL";
        
    }                                   
​
    return [prolificPID, studyID, sessionID]
}
</script>
```

-----

How to use `php` to record data:

Put this in your javascript. (`responses` is an object holding the data; `subjectID` is the subject user id; `outDir` is the folder where to store the data):
```
// get data string from response array
var dataString = JSON.stringify(responses);
// post response to server
$.post("logTrial.py", {
  subjectID: subjectID,
  dataString: dataString,
  outDir: outDir
});
```

And this should be a file in your experiment folder (*make sure it has appropriate permissions!*). Called e.g. `logTrial.py`:
```
#!/usr/bin/python

from datetime import datetime
import sys, cgi, cgitb, os, errno

# log any errors in /pylogs/
cgitb.enable(display=0, logdir='pylogs')

# get form data from JavaScript
formdata = cgi.FieldStorage()

# get subjectID and dataString (JSON stringified array)
subjectID = formdata.getvalue('subjectID', 'subjectID_NULL')
dataString = formdata.getvalue('dataString', 'dataString_NULL')
outDir = formdata.getvalue('outDir', '../data') # 'data' is the default directory

# make directory (and catch the error if it already exists; and throw the error if there is another issue besides it not existing, e.g. file permissions)
try:
    os.makedirs(outDir)
except OSError as e:
    if e.errno != errno.EEXIST:
        raise

# get string of current date and time
now = str(datetime.now())[:19].replace(':','-').replace(' ','_')

# optionally, could make it so that if there were no valid subject id, include date/time, but not otherwise

# write file in /data/ as 'A989SDF67SDFA5_2018-07-09_11-56-41.txt
outputFilename = outDir + '/' + subjectID + '_' + now + '.txt'
with open(outputFilename, 'w') as outputFile:
   outputFile.write(dataString)

# print header and 'Done.' message
sys.stdout.write('Content-type: text/plain; charset=UTF-8\n\n')
sys.stdout.write('Done.')
```