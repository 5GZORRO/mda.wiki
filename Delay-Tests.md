The last version (1.3.3) was experiencing major delays when handling a large number of metrics to monitor with a meager step for collecting values. That is the primary improvement yield on the new version of this component (1.4) and as thou can see below, the results were substantial, decreasing the delays.

Environment machine specifications: 4 CPU, 8GB RAM, 60GB DISK. 
Quick note: it is important to mention that depending on the machine that is running MDA, the performance might, or might not, decrease/increase specially when dealing with delays. Also, with, simultaneously, a large number of monitoring specs being posted, there might be some specs failing. But this last use case occurs with exhaustion tests.  

***

Figure 1: Delay (min) for scenario without aggregations and 100 metrics **(Version 1.3.3)** 

![](https://user-images.githubusercontent.com/32877599/118159013-6b735c00-b414-11eb-8197-7fd6cdcc70f4.png)

Figure 2: Delay (min) for scenario without aggregations and 500 metrics **(Version 1.3.3)**

![](https://user-images.githubusercontent.com/32877599/118159023-6e6e4c80-b414-11eb-9036-6b98a20fb150.png)

***

Figure 3: Delay (min) for scenario without aggregations and 100 metrics **(Version 1.4.2)**

![](https://user-images.githubusercontent.com/32877599/118159027-70381000-b414-11eb-9791-72b004746104.png)

Figure 4: Delay (min) for scenario without aggregations and 500 metrics **(Version 1.4.2)**

![](https://user-images.githubusercontent.com/32877599/118159040-76c68780-b414-11eb-8652-6c3a92c2df3c.png)

Figure 5: Delay (min) for scenario without aggregations and 1000 metrics **(Version 1.4.2)**

![](https://user-images.githubusercontent.com/32877599/119020877-a9352f00-b996-11eb-92ea-ff8c2d360596.png)

Figure 6: Delay (min) for scenario without aggregations and 2000 metrics **(Version 1.4.2)**

![](https://user-images.githubusercontent.com/32877599/119119658-4d64b780-ba23-11eb-868c-8397f92aa546.png)

Figure 7: Delay (min) for scenario with aggregations and 1000 metrics **(Version 1.4.1)**

![](https://user-images.githubusercontent.com/32877599/118159056-7a5a0e80-b414-11eb-94db-e7e2c40f5390.png)

Figure 9: Delay (min) for scenario without aggregations, 10 monitoring specs with 100 metrics each **(Version 1.4.1)**

![](https://user-images.githubusercontent.com/32877599/118159063-7b8b3b80-b414-11eb-9b8d-b4f31b8c023b.png)

Figure 10: Delay (min) for scenario without aggregations, 1000 monitoring specs with 5 metrics each **(Version 1.4.2)**

![](https://user-images.githubusercontent.com/32877599/119472655-523aab80-bd42-11eb-80c8-107466cf7726.png)

