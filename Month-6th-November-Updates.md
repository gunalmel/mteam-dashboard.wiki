### Update to Month 5th October requirements

From: Min Park <[phyunmin@umich.edu](mailto:phyunmin@umich.edu)>
Date: Thu, Nov 14, 2024 at 5:28 PM  
Subject: Re: [MTEAM-VR] Cognitive load json data for the front-end  
To: Kali YILMAZ <[kyilmaz@umich.edu](mailto:kyilmaz@umich.edu)>  
Cc: Vitaliy Popov <[vipopov@umich.edu](mailto:vipopov@umich.edu)>, Alanson Sample <[apsample@umich.edu](mailto:apsample@umich.edu)>  


> Good morning, Kali and the Front-End Team,
>
> We reviewed the updated dashboard during Wednesday’s meeting, and it looks fantastic! We have a few suggestions to make it even better:  
> 1. Unify User Selection: Unify the four user buttons for two graphs. When a user is selected, both graphs should update automatically to reflect that user’s role. Please place this selection control above the cognitive load graph.  [#38](../../issues/38)
> 2. Fix User Buttons Position: Position all four user buttons at the top of the graph so they are always visible, rather than appearing only when the rollover button is clicked (see attached image for reference). [#38](../../issues/38) 
> 3. Consistent Legend Colors and Order: Ensure consistent colors and object order in the fixation graph legend across all user roles: [#40](../../issues/40)
> * Tablet: Grey
> * Patient: Red
> * Team: Blue
> * Equipment: Yellow
> * Monitor: GreenOther: Purple
> * Other: Purple
> 4. Graph Title: Update the graph title to “Visual Attention.”  [#39](../../issues/39)
> 5. Y-Axis Title: Change the Y-axis title on the Visual Attention graph to “Proportion of time spent looking at each object/area of interest.”  [#41](../../issues/41)
> 6. Tooltip Object ID Display: When hovering over the bar chart, display the specific object IDs instead of the categories. For example, in cases like:  
> * {"time": 1727713674.8, "object": "Pump_Mask_Interactable_R(Clone)", "category": "Equipment"}
> * {"time": 1727713675.0, "object": "Defibrillator", "category": "Equipment"}
> The tooltip should show “Pump_Mask_Interactable_R(Clone)” and “Defibrillator” when hovering over the respective bars.
> 
> Thank you again for your hard work! If you have any questions, please feel free to reach out.
> 
> Best regards,
> Min