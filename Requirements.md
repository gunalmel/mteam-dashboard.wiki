This page is created to store the requirements artifacts and other project references/resource for software construction.

## Mock Charts to Plot Compression (CPR) and Virtual Reality Training Actions 

### Email from Vitaliy Popov on 06/04 to Mel

<img width="2127" alt="clinical_review_timeline_mockup" src="https://github.com/gunalmel/mteam-dashboard/assets/1005066/bb05a8a5-3d87-4c55-8a46-dd9058e9a66d">
<img width="588" alt="compression_timeline_mock" src="https://github.com/gunalmel/mteam-dashboard/assets/1005066/84722c0a-63cc-4090-98ff-df3620266db1">

## How to identify transitions in virtual reality training data in CSV format (actions + compressions)

### Email from David Lorch on 06/26 to Kali, Mel, Vitaliy & Alanson

> Sorry that it has taken a while to get this to you. When I went to look at how to formally describe how to find transitions, I needed to get some things clarified. Below is an explanation given by the VR developers (with attached images). Let me know if you have any questions/concerns.

> First of all the CR_SinLike waveform ID is used when a user is giving CPR to the patient, so the reason the heart rhythm bounces back and forth is due to users beginning and stopping CPR, in the csv file you should be able to find the CPR begin optional action right after the change in vitals (see image 1).

> If you are looking to differentiate between the stages I believe the most straightforward way is to parse the csv file for the performed stages. At the end of the stage an entry with the user that triggered the transition along with the "code" of that stage is logged. For example in image 2 the user completed the stage V-Tach 2D after 1m 44s from the start of the scenario, and then completed the V-Tach 2A.1 after 5m  41s from the start of the scenario. These entries can be identified from the (action) tag next to their ID and they can be differentiated from all other actions by their lack of data on the C, D and E column. These entries are logged right after the trigger action and signifies the end of that stage and the new stage is logged a few lines after (see image 3) So an easy way to get all the stage transitions would be to parse the file, once and identify all these entries.

>--
David P. Lorch, Ph.D.
Program Director
Global Challenges for the Third Century Initiative
University of Michigan
Medical Science II, Room 5801
1241 East Catherine St., Ann Arbor, MI 48109
[DLorch@umich.edu](mailto:DLorch@umich.edu)

![CR_VTach_CR_SinLike_Entry_CSV](https://github.com/gunalmel/mteam-dashboard/assets/1005066/8c9fb84e-beab-4a65-85d8-e0360d72b68c)
<img width="1291" alt="VTach_2B" src="https://github.com/gunalmel/mteam-dashboard/assets/1005066/af568be7-b1de-48de-be4e-86273f552491">
![VTach_2D_VTach2A](https://github.com/gunalmel/mteam-dashboard/assets/1005066/c69235a6-9e60-4907-92ec-9b8a90dbe5da)
