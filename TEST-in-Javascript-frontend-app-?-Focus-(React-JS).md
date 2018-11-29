# General view about testing, choice framework for AnalyticsWorkbench 
If you heard about testing your assumptions would be like this testing pyramid:

![screenshot 2018-11-29 14 17 20](https://user-images.githubusercontent.com/17232450/49225567-b041de80-f3e4-11e8-84a9-00f89485fe5a.png)

however, here is what going no JS Testing world.
**Static analyses > Jest test > E2E tests** number of tests we need to cover our probable errors.
![screenshot 2018-11-29 14 18 01](https://user-images.githubusercontent.com/17232450/49225566-b041de80-f3e4-11e8-8a42-fbfa4e09eea1.png)

what is our starting target about to test if our components and Modules in AW UI are showing correctly or not, that why we need E2E testing . to achieve this goal we need web driver.

   __`"E2E test won't tell what failed exactly; it just tells that sth is wrong with our application." `

**E2E features** 
1. Very slow 
2. Unreliable 
3. It hard to know what causes the failure





RESOURSE : **https://www.youtube.com/watch?v=veb-xTGZulY**