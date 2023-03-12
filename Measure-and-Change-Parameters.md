About how to measure the dimensions of your external monitor and laptop and make this product fits. You might need a vernier caliper.

- [Parameters in Fusion 360](#parameters-in-fusion-360)
- [Measure Your External Monitor](#measure-your-external-monitor)
- [Measure Your Laptop](#measure-your-laptop)
- [Leg Position and Length](#leg-position-and-length)
- [Simulate & Do A Test Print](#simulate--do-a-test-print)

## Parameters in Fusion 360

<img width="990" src="https://user-images.githubusercontent.com/3784687/224082306-b1b41b33-ae39-42b5-bf36-3934ae7b851b.png">

_(or press the <kbd>S</kbd> key and type in "Change Parameters")_

Here you can find a list of adjustable parameters:

<img width="1266" src="https://user-images.githubusercontent.com/3784687/224083748-056d028a-70f9-4fca-aaa5-c01f741467e7.png">

_TIP: Uncheck "Automatic Update" on the top-right so that you don't need to wait for re-computing every time after a single change._

If you see any error or warning (red or yellow) in the timeline after updating parameters, it might be caused by fillet sizes, try adjust the errored fillet to a smaller value.

### Parameter Sets

Some [parameter sets are available in the repo](https://github.com/zetavg/Vertical-External-Monitor-Mount-for-Laptop/tree/main/Parameter%20Sets). They can be imported with the [Parameter I/O](https://apps.autodesk.com/FUSION/en/Detail/Index?id=1801418194626000805) plugin.

> Roll history marker to start before importing paramters.

## Measure Your External Monitor

* `monitor_thickness` - the thickness of your external monitor; choose the thickest part. <br /><img width="833" src="https://user-images.githubusercontent.com/3784687/224087207-dcfe0450-fc9c-481e-849f-4da5a994114f.png">

* `monitor_corner_radious` - the radius of the corner of your external monitor; you might need to choose the less-rounded part. <br /><img width="901" src="https://user-images.githubusercontent.com/3784687/224088879-18e3fd01-345c-48db-b6ca-b31423e7d15b.png">

* `monitor_side_draft_angle` - the angle of the side of your external monitor; use the front side of the monitor as the base plane. The left and right sides are assumed to be the same. Normally this will be a negative number. <br /><img width="663" src="https://user-images.githubusercontent.com/3784687/224090493-e25b38ab-32cd-45a1-a696-78d66493ed99.png">

* `monitor_bottom_side_draft_angle` - same as above, but at the bottom side. <br />![](https://user-images.githubusercontent.com/3784687/224091876-5997a04b-abcc-46ff-a3c5-c909fbed518e.png)

* `monitor_front_side_radius`, `monitor_front_bottom_radius`, `monitor_back_bottom_radius`, `monitor_back_bottom_radius` - the radius of the edges of your external monitor; you might need to choose the less-rounded part. <br />![](https://user-images.githubusercontent.com/3784687/224093374-18cad276-5206-44a1-98b8-eeab5be86857.png)

* `monitor_width`, `monitor_height` - the width and height of the **front side** of your external monitor. <br /><img width="720" src="https://user-images.githubusercontent.com/3784687/224096525-6c673cbb-95b7-4f4b-9b1d-2f011d574520.png">

* `mount_hook_vertical_position` - let it be a value that the mounting hook will not block the screen of your external monitor but also be deep enough to provide a stable mount. <br /><img width="934" src="https://user-images.githubusercontent.com/3784687/224101381-cf52d433-8ae1-4457-acf7-d8ac6e25a318.png">

## Measure Your Laptop

* `mount_hook_depth` - let it be a value that the mounting hook will not block the screen of your laptop but also be deep enough to provide a stable mount. <br />![](https://user-images.githubusercontent.com/3784687/224102904-9a9ead19-f8e3-47ed-b5be-ecac36fe3e84.png)

* `mount_hook_thickness` - decide a value that will not be too loose but also provide enough offset. <br />![](https://user-images.githubusercontent.com/3784687/224103521-bc71433a-c9ac-4b02-ac1d-e2b2d58da7f8.png)

* `mount_hook_width` - you might need to adjust this if your external monitor is much larger than your laptop, incase it don't reach. <br />![](https://user-images.githubusercontent.com/3784687/224104408-c26dbbec-f7df-4d0d-9ecb-ac5e9c40b012.png)

## Leg Position and Length

Change `leg_vertical_position`, `leg_length` and `leg_max_open_angle` based on the size of the laptop, external monitor, and your usage.

![](https://user-images.githubusercontent.com/3784687/224116991-9cd0d1ea-c244-45fa-b585-4fdfba04c0d2.png)

Note that the actual length of leg might have a 1~5mm offset base on the radius of the feet pad. 
<br /><img width="906" src="https://user-images.githubusercontent.com/3784687/224117164-9266a8e7-19a1-4005-acfe-d9c76aea6f59.png">

## Simulate & Do A Test Print

It's recommended to do some test prints (unsuppress feature group "[Test-Print] Test Print Mount Hook" or "[Test-Print] Test Print Monitor Slot") and simulate your usage in Fusion 360 before going for the actual production. <br />
![](https://user-images.githubusercontent.com/3784687/224117744-e90db8c5-f49c-4f81-8f83-3dbd063a5bbb.png) 
<img width="288" src="https://user-images.githubusercontent.com/3784687/224117797-6bcd421a-8131-46a4-aa83-8fe58cd6b159.png">

