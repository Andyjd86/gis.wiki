The default transformation for OSGB36 in QGIS 3.4 is not accurate enough for our needs. Depending on where your data is in the country, there could be a 2-3 metre difference between ETRS89 and OSGB36 when reprojecting. The Ordnance Survey introduced a more accurate method of transforming these coordinates using accurately measured base stations. The most up to date version of this is called OSTN15 (replacing OSTN02). This is what we will be using in QGIS to gain a better reprojection accuracy.

To understand why Great Britain has a new transformation model called OSTN15 please see the Ordnance Survey blog post titled [Why the updated transformation model?](https://www.ordnancesurvey.co.uk/blog/2016/09/ostn15-new-geoid-britain/)  

There is some more detailed information in the following PDF files.  
[A Guide to Coordinate Systems in Great Britain](https://github.com/Andyjd86/gis/blob/master/Information/A_Guide_to_Coordinate_Systems_in_Great_Britain.pdf)  
[Transformations and OSGM15 - User Guide](https://github.com/Andyjd86/gis/blob/master/Information/Transformations_and_OSGM15_User_Guide.pdf)

***
```diff
+ After installation, a number of files are required to set up several aspects of QGIS
+ ready for production use. All of the files required are ready to download from the
+ <> Code section of this repository.
+ If you have already done this, please move on to the next step.
```
***

To take advantage of the more accurate transformation model in QGIS, a few steps need to be implemented.

* If not already open, open QGIS 3.4 and start a new map view.
* Add a basemap. Click and drag the ``Google Satellite`` basemap to the Layer Panel or right click the basemap and choose **Add selected layers to canvas**.
* Click on the **Data Source Manager** button ![](https://ialvfa.ch.files.1drv.com/y4msjRmne_D2124z2TcfsN5_guOfqUVWzVSkFGHd2_QEFUKYlvEf7AQpCGFy5WPQDNLaQe5o40WRAdN7vk34BlaHFQc9C9u2EIEog7cRu-ZwXd8xsUukrJVt1Vh84RW5oZ5u4URyu7ZYGn1QdQtDxOIHgQTLOItZXxz0n53QBwoPf5Beh9dXYXfpbB-rMaIUcAscS9URDnnKCIeq4fg4gvuNA?width=33&height=31&cropmode=none) to bring up the following window.  

![](https://iajb5w.ch.files.1drv.com/y4msbaNXACZdawFGn04KUZeH_LVPl21XbysSHHSRBKQf_Lzq3Ke8lzuDdRG6X2XW54iXs71EMfi6I_BxmI2gU9o3pXKhXROh0GYHSiIDEVbuQSyW1Ql6KjW1D5_bagvKLxNnrCVnPU4cgfdyntLpvz62aOZuXKg5pr-6dI9s_fFTS00g-cbh20kmVKcORz2QCaxhrlR6ArM-IU9802aqtTqOg?width=1002&height=687&cropmode=none)

* Click on the **SpatiaLite** option in the left panel.
* In the connections window, click **New**.
* Browse to the location of the downloaded files and choose ``Installation\osgb_calibration.sqlite`` and click **Open**.
* If the layers do not show up, please click **Connect**. You should then see a number of layers listed, as in the table below.  

![](https://wgaqda.ch.files.1drv.com/y4mezv-1-4TFWOPexo7OIMr7lpvsEjUiKIYyYgWPEPmQp58Kjv-7w_iES-VDBvBuK--vPLEyOYcemfzxS2uRYnsiaZ1VlB-ZLwoyOoHj8ZsP-RF7dTS_-_V4NdpLGt-TOEgSrz7ecCFGvdLjoAlPP2DT7JUemdnzSH5Sr4GQTKo493fLib03J8Z7Cih3Vfm_8v3i4GsP3oatz1iQA5VDwunxQ?width=1002&height=687&cropmode=none)

```diff
+ The information in this layer is derived from the OS reference stations, each of which
+ are accurately defined to both OSGB36 and ETRS89 coordinate systems.
+ Therefore each of the points is at the same location per station.
```

* Select both ``osnet_etrs`` and ``osnet_osgb`` and click **Add** to add them to the layers pane on your map.
* Click **Close** to close the **Data Source Manager**.

***

* Open the ``osnet_osgb`` layer attribute table, either by selecting the **Open Attribute Table** icon on the toolbar ![](https://ialcww.ch.files.1drv.com/y4mqFK71isZrSlQuIYDDVcKLzN38EVr-F_2152Fx3fWefAR3EccVKaH3es0lqw16FhaEJbGPa1oYQ928jMDGJ6WsWJ5SD_Oj_qlpwCZdPSf9WdNWHLce5FtrIM0Yp7NipBjOjSpXabumSn9wT5jMAtBxnxzin26OJGXOMaHTKUm-wO20i-wBn3LV4fk06_IehisoYcAobUY-5i7UwqUlqOPEQ?width=33&height=33&cropmode=none), or by right clicking on the layer and selecting **Open Attribute Table**.  

![](https://iaj30a.ch.files.1drv.com/y4mzhm41yrq4Hh13B0B8zsmEIVf_wA5ilVDNh9mYCHYO5BOayO8yh69Ih_RL0VBgGi6qRq_2m2tG6M2hi_efp6ky0rUHMb-29Vbse1QBlTc6vYTztg_VksihM092cfy7XbjxI8iU0N_6iIF_ESF_sAxNoMpKeSWbc-u_hqX2CWT1cYBnguY1UTTDum3IueTImuqCuwr5qN2wPYST2cq1IPr6g?width=498&height=832&cropmode=none)

* In the attribute table, scroll down and select the record with ``id:32 | Stn ID:DUNG``.  

![](https://iailqg.ch.files.1drv.com/y4mxD9DFVxdQMKONFewqHi7WI_Hr0y6Cdsg8HUPrOrKiehzRiuz4JkGSbU5WigdOhXv8gn9k1dJY20e6nNdlLvYnOhJ3uwPD1FNQRcep0IsxqpvDcLUpKrAnw06hzS6ohG99DizmFU1n-OKls6WzdUTBmJem02r2fZst02hpTUXRYebdDlAd6NOA-slvMJQs2ReedPAe0lgVXXdJxDffAOxSA?width=1920&height=1032&cropmode=none)

* Zoom to the selection on the map using the **Zoom to Selected Layer** tool ![](https://iai6oa.ch.files.1drv.com/y4mjtybBCN_xHf8QjOZfDRhrvgzzIflsjIzts6GFxdpKIFTvNxfUOHzNN4V1IBXPiMFGHHaX4fq4jij7dxQBy0ga3dxPVnBJ_Ejss6n21mkDJO2vZ1jGlgCM_fKm993sRqfH1GgoyTdPh3HbHxWj13vxEz431Lf2G-LaOjQY1Bhu6DslJW6PdPEhzW8RCINYHdZjChTvh0vb4T98NljVbebqA?width=23&height=22&cropmode=none).

* Using the default transormation models you should see that there is approximately 2.5 metres between the two points.  

![](https://xtkfca.ch.files.1drv.com/y4mbyQBcccpDXQYjrRWh_leNDanGk8Au68WBiBah6CRN9H9MWTQeBSTxCDTF8KsiMaQh3Z556DgG0Ha4D-d7p6HrsK9Wr15wsD6rRwLH-yNJqPzhcN_PHWKbtFQ3oEeXK0SdhdGrm4_8npDXIVtUmdDEhunNttC5pvKvWkNy7OBuqOmXm0qm4f6X5XdaBTC1Lvqlj_bN-0b-Z8FBUkeK3e1AQ?width=1920&height=1080&cropmode=none)

***

* **In Windows Explorer** navigate to the location for the downloaded files. In another window navigate to ``C:\OSGeo4W64\share\proj``.
* Copy all three of the following files into ``C:\OSGeo4W64\share\proj``.  
``Installation\OSTN02_NTv2.gsb``  
``Installation\OSTN15_NTv2_ETRStoOSGB.gsb``  
``Installation\OSTN15_NTv2_OSGBtoETRS.gsb``

![](https://xtloeg.ch.files.1drv.com/y4mtoG5-D9KP0k3iys3s3c9QRaOhIqJtmSVAX3YFSaTh7YLy7azYPZpkYAXXqGH_IyEFoowsFhzC3ItI_-kPRpZBbBIgRcgswWWqZTyyfWOaytkqt0eUKzWJBZ6x6l1rwdBuVjGvEwfgRDUYimtSnhinV_cRLJDX6nst90urrjACGde8pOWGNGnU6BhERrgHZJLufTKVG4Z3OXeBs9Y56pqxQ?width=1920&height=1080&cropmode=none)

* Back in QGIS open **Settings > Options** from the menu bar.
* Select **CRS** in the left pane.
* In the **Default datum transformations** menu, tick **Ask for datum transformation if several are available**.
* In the **Enter default datum transformation which will be used in any newly created project** menu, click the green + icon.

![](https://xtisig.ch.files.1drv.com/y4m0mMdjO9AKM_r0SXIGLlh_zdvn8QAuucdjQSW7hL3nfu747zf73G8INituYsokkoC6i3JyP_bozhaxK_xlkyzkRnjya7WUGBsvWRmVpsWumSw2LXj4dqsPWY_Q6StCI38LH1RbMsBnpiJqRk70rRkwKaQp2N8YpNTGy1JLmx9TqUOC90b9kAGZAghgUVD94y4U5exmEJTj3kEJ_-aonVN6w?width=1920&height=1080&cropmode=none)

* For **Source CRS**, click the **Coordinate Systems** icon.
* In the resulting window, type ``ETRS89`` in the **Filter** bar.
* Choose from the _Geographic Coordinate Systems_ sub menu, the ``ETRS89`` **Coordinate Reference System** with **Authority ID** ``ESPG:4258`` and click **Ok**.

![](https://xtktqg.ch.files.1drv.com/y4myozV7Kbwx6ZSB403zhYe57HbTQXCNbVUoT79avMg-ggL8cltk-9IKOTzQRXLh9LC8z6AT4cVwzny24jQ1mXicZ6tsj1vi1LZu4h9wwiHJFuaJVleDfrFn_5jRJvJ74_BoucJdlPKzIJLKl-rbzMYO_rzoJyQFKi01BF-zh12H5NrgJlykov6L6yxr309Xf5D8lUdQNu9WyTVqMmkcpq9Xg?width=1920&height=1080&cropmode=none)

* For **Destination CRS**, click the **Coordinate Systems** icon.
* In the resulting window, type ``27700`` in the **Filter** bar.
* Choose from the _Projected Coordinate Systems > Transverse Mercator_ sub menu, the ``OSGB 1936 / British National Grid`` **Coordinate Reference System** with **Authority ID** ``ESPG:27700`` and click **Ok**.

![](https://xtieqa.ch.files.1drv.com/y4mCVAOSoTa0d8WfEqVWimjOWTn66dnjTtOHqcAZssn8N45MI00BsrKgMI-FLnx2LjIVLr_2teoCjuz_mm3vKXofsurgl3dTy1hN_NbSigsJsR-kvCjoKRLscR6YjsUFcugyGPIZ17M8341WbtbxMeJn6W03n122pV3EU20IqrBjPtW9Ux8QMDM98Sn6WvHTl7GaLMCYJ1BF6UNhM5Wi7HXYA?width=1920&height=1080&cropmode=none)

* You will then be presented with a list of transformation options in the window.
* Tick the **Hide Deprecated** option to remove older transformations no longer in use.
* From the list select the option that matches the one highlighted in the image below.  
**Source Transformation** ``+towgs84=0,0,0``  
**Destination Transformation** ``+nadgrids=OSTN15_NTv2_OSGBtoETRS.gsb``

![](https://9xtfcq.ch.files.1drv.com/y4mwQLG0XrZdG5Gx66Pu6vIiyAOOOTqmywUuW1id3KIcSiHSKXKKtNnjREtnC2xG2Uf2k-ySTr2R757Rgcmw2b1e9h20MZYeZ5AIZy68_-vBYGyqZ-eyt98nJwbQ-D3f27kXkd1Od9adaesz82iMEoDGP5HkKLymbWIh_jFNXM7DVqRTyd8YwH3jlKSL1qd-A8ZRc1mGQPx0IAXqTTQrRU3aQ?width=1920&height=1080&cropmode=none)

***

* We now want to change the coordinate system to OSGB 1936 to better match our data. We can do this by clicking the **Current CRS:** button in the bottom right of the program ![](https://jbfpiq.ch.files.1drv.com/y4mvgkkMyHngj9B8on0rkTS2HtRQDaIGDmBGVKCOoFxLqL_mpAOegqbWfKiTZhWaif3NUh2NB9oIfU-n3iyomX5x5ZEVp-BBMppb1vODTU1ccr-44lSymWRcevb11bJN_qy8DVBca5jTnPb-OpvMT58SzO2m4L7LJnzsqnsmahnwU7h9vHur1F-czJSOqtdBQO2mTjIszBKcNyJnMd8Zh7VkQ?width=111&height=32&cropmode=none).
* This brings up a window similar to the ones we have seen above. In the **filter** bar, type ``27700`` and select ``OSGB 1936 / British National Grid`` **Coordinate Reference System** with **Authority ID** ``ESPG:27700`` as before and click **OK**

```diff
+ You may find this choice will show up in the
+ Recently used coordinate reference systems menu.
```

![](https://wgb1qw.ch.files.1drv.com/y4mKQIdyzC9PxQQOKVPKiNKIocVaGO4G4qYG_j2pgXBY4NiGpLJ6SzqONKWq_iLa2yISRnnK4seGE-Pkl-olsp-wgV16gb7uwnYZeFQ-HbP-RmRjQUv6BHw3XKerVIbcvoR-F8paPPtrPSh3eh0kVzDvxojeOZv2SjNTDgHR5kujo35SW-ga_X2IhtKnvMltQGUeWDsSF7__LBUgnH5Q8yqww?width=859&height=867&cropmode=none)

```diff
+ Each time you change the coordinate reference system,
+ any layers that do not have the same projection,
+ will present you with a choice of which transformation to use.
```

* You may get presented with the following window.

![](https://wgbncq.ch.files.1drv.com/y4mq-2VN9Ekc2x3n1VsUU59gpak2oLEtJ8usU1sVc65e-x9aIYCkHs_SP0jD0VFk_7GB8iqsN2Hp3VQbIoC3F5d1g9PbK2sv2Ryottv5mGgaVBKpEPtM-BAu66gresfL_i2Lp1SKoQTw1vyPdQNxgYhpoq05ZSNh9R78doJK75w4jQk9OgAG3DnxFiPkLRNSAZY1d4NIVUAiMcAFxwtXl-FBw?width=1144&height=808&cropmode=none)

* If the **Source CRS** is either ``ETRS89`` or ``WGS86`` and the **Destination CRS** is ``OSGB 1936 / British National Grid`` then use the option  
**Source Transformation** ``+towgs84=0,0,0``  
**Destination Transformation** ``+nadgrids=OSTN15_NTv2_OSGBtoETRS.gsb``

```diff
+ As we can save the default transformation for specific CRS transformations,
+ we may decide to choose the defaults for a number of common scenarios.
```

* Double click on the ``osnet_etrs`` layer.
* You should be presented with the same window as in the step above. Using the same options select the correct transformation.

![](https://wgbncq.ch.files.1drv.com/y4mq-2VN9Ekc2x3n1VsUU59gpak2oLEtJ8usU1sVc65e-x9aIYCkHs_SP0jD0VFk_7GB8iqsN2Hp3VQbIoC3F5d1g9PbK2sv2Ryottv5mGgaVBKpEPtM-BAu66gresfL_i2Lp1SKoQTw1vyPdQNxgYhpoq05ZSNh9R78doJK75w4jQk9OgAG3DnxFiPkLRNSAZY1d4NIVUAiMcAFxwtXl-FBw?width=1144&height=808&cropmode=none)

* The settings window will open after this. Just click the **OK** button to close it.
* You should now see that both ``osnet_etrs`` and ``osnet_osgb`` layers lie over the top of each other.
* Zoom into the points and you should see that the distance between the points is now ~1mm.

![](https://xtjphw.ch.files.1drv.com/y4m0D7j0_zm28HEJttymPYKusEnpGQXS5EdZBkdzGhNlQmzx3agt9EaI_h39R-SzwwVE9Ixyg2ngkDl-kTRhLIdBFNGXoChEg1Pbh4C0CJTYbHx3RhvVxSrITVt4wg4F6bvrDIqgv66dDpC2RwYXsNvl-wls3i0MW3UFCvKnxfnQkJGSivQIwORI5YjPYwCVCSdse8_nbJG01yE5Enj6yzd7Q?width=1920&height=1080&cropmode=none)

* To be certain check some of the other points in the layer.

![](https://jbdofq.ch.files.1drv.com/y4mM072BbXOrlv12uc3Y4crx5s26bY68egKAQqxjv90FZBazifuQ8FCx4UHBNb_PD7WovkrV04XABY3ipIyJhYpFruHZ-wkQzojb4_kX34XyZrPyV0LupbEb1ujrQO0i5jIcXhmigO4OviQnaYvNU6K5HUAwnul6H62ivyLUOl3AkE11pAM9_sAPayagUBXoXRYitjFYjnGBs0lmttlojYcLg?width=955&height=818&cropmode=none)

***

* The last step to ensure that QGIS is using the correct transformation model, is to reproject each of the layers into their opposing coordinate systems.
* Firstly click on the ``osnet_etrs`` layer in the **Layer Panel**. Then zoom back into one of the base stations so that you can see both points.
* If the **Processing Toolbox** is not yet open on the right-hand side, click the **Process Toolbox** button ![](https://yuevng.ch.files.1drv.com/y4m2axzccOvv993r1eQdivj2NKEdNXyCp9bkrE4u-VoeuKtEc7O_jd0zyPaCwqVkHexyDIdrjn2mkcXnx_SkhMm0L3P4OMOe2u-sP0oFgfju8o72oiSyAGgVN7-PHYkHjPaXwkLewo9ZatxE8rhKA7h3HQmY_NIt6YUIPTAotOUfW8IxugzMCBN7zUXbERPxydrprcOGuphwaONxP-xnYwdgA?width=31&height=30&cropmode=none) on the toolbar, or from the menu click **Processing > Toolbox**.
* In the **Processing Toolbox**, type in the **Search** bar ``reproject``.

![](https://yucukg.ch.files.1drv.com/y4miaydmB6nODxLWX1K9LDyk7h4Yh083ZA4qLeT47OMUNPlc0x1VKuPSR43EdMgJUiwY4oj53Gm92YXldlzQ9OGGPbJiqssKRlK89j9yrGwdViCILLIaFwYjQb7EnEcXyO9bU1SO6pw3F7RE_zBfJPcQrZaAi9CLb8BCVMmjFF_LDWqK6us4ktc2ceIfZkgV7TnCGDQ0fB_RQD8CS0hF_iD7w?width=2560&height=1032&cropmode=none)

* From the resulting choices under _Vector general_ select and double click ``Reproject layer``.
* You will be presented with the following dialog window. Fill in the options as shown and click **Run**.  
**Input layer**: ``osnet_etrs [ESPG:4258]``  
**Target CRS**: ``Project CRS: ESPG:27700 - OSGB 1936 / British National Grid``  
**Reprojected**: ``etrs_to_osgb_test``  
**Open output file after running the algorithm**: Ticked.

![](https://yud5tq.ch.files.1drv.com/y4mcyfhAKFKLBpdElej3TN20Obz-UPb0IG0DgjOW8RftXz8faG2gD5cAWr2Ad206HSAFsAwRsXEui4JsWhj3Yg96eiB4Kaw7stig3Mt4y35bcs6cAN2KuzttPjWTw-Kq--ORSSHy5WaC--tNBxk0eW_KjUhbUVr_GBBW84IQ4fR4jEpY_l4xQwjF173G5zt__GY3ioFq9PuW6pZ77PPP84WOA?width=1561&height=643&cropmode=none)

* Once the algorithm has completed, click back on the **Parameters** tab and run the same process, but this time using the opposite settings, as shown below.  
**Input layer**: ``osnet_osgb [ESPG:27700]``  
**Target CRS**: ``ESPG:4258 - ETRS89``  
**Reprojected**: ``osgb_to_etrs_test``  
**Open output file after running the algorithm**: Ticked.

![](https://yudkew.ch.files.1drv.com/y4mdrmq4QApQHKlrGmLKRf1NjjLm3VR5SceeOaQa8WD6jjQhy0Hw_usvFpw09W9CreaX0b5JqVfr1A-DF0bWwTXRTh79BqZCBTbB8cZ-uI7_S4kW9qxwpi9FU128NT846cqd47ULlyLJUNarx4p73n17MYmfj0Sj0DRkcZ11Eyn3Q51dTuUf_FGylq3Y7C55WsIzlc4YQqcbfEJ3n_K0tecRg?width=1561&height=643&cropmode=none)

* After the algorith has run, click **Close**.
* You can see the results in the main window. The key thing to look at, is whether the two new points are reprojected within a few mm of each other.
* What you will typically find is that the reprojected point will sit on top of the point it originated from, rather than being reprojected over the top of the point with the matching coordinate system.
* As these are within a few mm of each other this is within the error tolerance expected, and well within project level tolerances.

![](https://yucbcq.ch.files.1drv.com/y4mPV4nGyYhWUwZN5cefqzN0-hrqqNmXzhg2xvQzPZcynwElKnNKqjB4SClgGafaxY7cxUBeLi2PIgsYRF6u_XHOken9WkYSn9rKE53i7PyA5-zKgdvn8DjgA6K-yxzEwGHVatTOfeIym2s_EiO4DxzI0fh9_VHrZ-dkvvzp4MhTxHyy65dFFDmTbtnclzbHe3QksU1oK9S3NSAYyKBeP1jfQ?width=2560&height=1032&cropmode=none)

```diff
- It is critical that for each project using this method we manually check
- a sample of the data using an independent online checker to verify that
- the transformations are working correctly.
```
