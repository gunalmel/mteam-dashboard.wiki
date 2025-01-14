### Update to Month 6th November requirements

On Tuesday, December 10, 2024 at 04:28:22 AM EST, Vitaliy Popov <vipopov@umich.edu> wrote:

From: Vitaliy Popov <[vipopov@umich.edu](mailto:vipopov@umich.edu)>
Subject: Re: [MTEAM-VR] Cognitive load json data for the front-end
To: Kali YILMAZ <[kyilmaz@umich.edu](mailto:kyilmaz@umich.edu)>
Cc: Min Park <[phyunmin@umich.edu](mailto:phyunmin@umich.edu)>, Alanson Sample <[apsample@umich.edu](mailto:apsample@umich.edu)>, Melih Gunal <[gunalmel@yahoo.com](mailto:gunalmel@yahoo.com)>
>
> Hi Kali,
>
> Sorry for the delay in communicating the changes. I have been on a research visit in the Netherlands for the last 2 weeks.
>
> Here are the latest change requests from the team:
>
> 1. A vertical line that goes across all data modalities and is in sync with the video. The red color may overlap with the patient's red color in the gaze graph. Alternative color might be needed.
> 2. Could you experiment with freezing the top video player pane? So when one scrolls down, the video is always visible. If we display the dashboard on a large enough screen, this would not be a problem, but I forsee various implementation formats (laptops, smaller screens).
> 3. Is it possible to display information from the last column in the CSV file when hovering over the detected errors? See the screenshot below; now when I hover over, it shows "01:31, Order EKG". Ideally, it should also show "Good CPR saves lives! Don't interrupt CPR for an EKG." The message that is associated with that specific error. So the instructor and learners could see the teachable/takeway point quickly. Does that make sense?
>
>![image](https://github.com/user-attachments/assets/6c9f1cc3-fc11-450c-add4-321ac2d5407c)
>
> Please let me know if something is unclear and/or if you need further information.
>Many thanks,
>-Vitaliy

On Mon, Dec 30, 2024 at 11:44 AM, Vitaliy Popov <vipopov@umich.edu> wrote:

> Hi Mel and Kali,

> First of all, I apologize for my super delayed response. A bunch of deadlines were waiting for me when I returned to Ann Arbor from my EU research visit. I am finally catching my breath. 

> The dashboard looks comprehensive and reflects exactly the features we discussed. The time report is fine too. I only have minor comments: 1. the video player is a bit jumpy when scrolling down from "Clinical review timeline" (CRT) to "Cognitive load" and "Gaze." Once you get past the CRT, the video player behaves much smoother. 2. We will need a drop-down menu to select different simulation sessions (probably based on date) to display.

> I do not envision any major technical development at this point. On our end, we plan to do small trials with the cardiac arrest instructions where they practice using this dashboard. On the technical side, we will test how quickly we can get the data through the end-to-end pipeline, i.e., new data collected -> visualized on the dashboard. 

> What are your suggestions for handing over the front-end code? I will also talk to my budget admin. person after the holiday break to initiate the payment to both of you.

> Thank you so much for your outstanding work and Happy 2025!
> -Vitaliy