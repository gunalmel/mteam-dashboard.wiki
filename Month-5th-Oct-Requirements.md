Vitaliy, David Lorch, Alanson Sample, Min Park, Bryan Harmer, Kerim, Melih met on 10/11/2024 Friday @12:15 to:

1. Discuss the integration of cognitive load and eye-tracking data representations into the latest dashboard version. Attached is the dashboard mockup.
2. Determine the pipeline for data pre-processing.
3. Determine the process for the React code transfer to our server.

# Cognitive Load Visualization

See [mTeam_dashboard_mockup_Oct_9.pptx](https://github.com/user-attachments/files/17499232/mTeam_dashboard_mockup_Oct_9.pptx) for the mock of Cognitive Load Plot

## Overview

#### 1. Data Sources

The cognitive load data will be provided in a JSON file.
The clinical actions data will be provided in a CSV file.

#### 2. Stage Alignment

The stages/phases across different data sources (cognitive load, clinical actions, and video) must be aligned.
Stage lines on the Actions Scatter Plot should match the corresponding stage lines on the cognitive load plot.

#### 3. Plot and Video Synchronization

The Actions Scatter Plot and the video timeline must be synchronized.
The cognitive load plot will include a selector (such as tabs, buttons, or a dropdown) to choose the performer of the simulation, allowing the plot to display cognitive load changes over time for the selected individual. However, the video and Actions Scatter Plot will remain unchanged regardless of the selected performer.

#### 4. Pre-Processed Cognitive Load Data

Pre-processed average cognitive load data will be provided to the frontend.
The frontend will not perform any calculations for cognitive load averages.

#### 5. Video Alignment

The video data should be trimmed to align with the start of the simulation.
The team is exploring automated methods to detect the video's appropriate start and end timestamps.

<img width="748" alt="image" src="https://github.com/user-attachments/assets/52bdc255-3a25-41f5-ac95-59f4762ddb7c">

### Data

#### [Min Park](mailto:phyunmin@umich.edu) on 10/22/2024

[cognitive-load-data-102224.zip](https://github.com/user-attachments/files/17499365/cognitive-load-data-102224.zip)

> I am sending you five JSON files that contain cognitive load data for the airway, compressor, defib, and team lead, along with the smoothed average data.
>The data is in a two-dimensional format with the structure (time, cognitive load). The time values are in integer format as Unix timestamps, so feel free to convert them as needed. All the timestamps are aligned across the data sets, and NaN values are present in cases where data was unavailable.

>If you have any questions, please feel free to contact me.

#### [Min Park](mailto:phyunmin@umich.edu) on 10/30/2024

[visual-attention-data.zip](https://github.com/user-attachments/files/17623607/visual-attention-data.zip)

> I am attaching gaze data for 09/30/2024 session
the format would be time(unix time), object, category order
for example, 
```json 
{"time":1727713666.5999999046,"object":"Middle Part Vital Cognitive","category":"Monitors"}
{"time":1727713666.7999999523,"object":"Middle Part Vital Cognitive","category":"Monitors"}
{"time":1727713666.9000000954,"object":null,"category":null}
{"time":1727713667.4000000954,"object":"NetworkUser2","category":"Team"}
{"time":1727713667.7000000477,"object":null,"category":null}
{"time":1727713667.9000000954,"object":null,"category":null}
{"time":1727713668.2000000477,"object":"NetworkUser1","category":"Team"}
{"time":1727713668.5999999046,"object":null,"category":null}
{"time":1727713669.0,"object":"Pump_Mask_Interactable_R(Clone)","category":"Equipment"}
```  
> note that the time is rounded by the first decimal unlike the cognitive load as the gazed is tracked in milliseconds
the plot we are expecting would be a stacked barchart that shows the proportion of the gaze in regards of category with the sliding time window
let me know if you have any questions!

## [AI Agent Summary for Action Items](https://tldv.io/app/meetings/67094ef73af10f0013d715f0)

1. Start with the cognitive load visualization, using the data files that will be provided. [33:25](https://tldv.io/app/meetings/67094ef73af10f0013d715f0?t=2005) 
2. JSON file(s) containing the cognitive load data will be sent, as well as any pre-processed data like averages, by the end of the day. [42:22](https://tldv.io/app/meetings/67094ef73af10f0013d715f0?t=2542) 
3. Once the cognitive load visualization is complete, will have a separate meeting to discuss the gaze visualization and how to integrate it into the application. [48:15](https://tldv.io/app/meetings/67094ef73af10f0013d715f0?t=2895) 
4. The video file(s) and CSV file(s) will be provided for the action scatter plot. [27:55](https://tldv.io/app/meetings/67094ef73af10f0013d715f0?t=1675)
5. Revisit the data pipeline and file transfer process when it's time to integrate the new data sources (cognitive load and gaze) into the application. [40:47](https://tldv.io/app/meetings/67094ef73af10f0013d715f0?t=2447)  
6. Discuss how to handle the video file timestamps and potentially automate the process of trimming the video to the relevant section. [31:03](https://tldv.io/app/meetings/67094ef73af10f0013d715f0?t=1863)
