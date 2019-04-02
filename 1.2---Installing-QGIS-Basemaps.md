```diff
- Please note, there are specific rules to follow when using Basemaps in Project Reports.
```

***

```diff
+ After installation, a number of files are required to set up several aspects of QGIS ready for production use.
+ All the files required are ready to download from the <> Code section of this repository.  
+ If you have already done this, please move on to the next step.
```

***

* Open the ``<> Code`` section of the [GIS Repository](https://github.com/Andyjd86/gis).
* Click on **Clone or Download** and choose the **Download ZIP** option.

![Download Zip](https://wgac5g.ch.files.1drv.com/y4mjwZ6QPX4MP5TgeDPMTRjjwgERW_FfhlVRgpkDwLW3MTgXuhOEVD2I3faZSMuly6omfJdOqusnsOkODdGb5ZFeUGf2fuzioSvbYO6ZBxWrmRkF8-1gcTi5jWhM9VEtWRx9maKqst9_esaq_N23sWbm8oKxvhYpEyz9Wceg1OmDn52MGY2210ayjNHnIjcF_ERrf0uXD2W017DLnO6cFadxg?width=1920&height=1032&cropmode=none)

* Save and unzip the ``gis-master`` folder to somewhere for use in later steps.

***

* In QGIS, Open the Python Console by clicking on the **Python Console** icon ![Python Icon](https://wga4zw.ch.files.1drv.com/y4moL-ZxJqS5jCkB_qB59AsoXOt4yg8GYwzFuQVaMmUtZWLnw7oK2LtGulKFWMMeCGplgjeSBI8OM_4BXAS7HrLN96OXhfYfMX4XBjLSIWFEc9wcnvwrtkbBXvxfKKQM5TLwkcclDwX0-Zgy93ktmjQjj8QCcZQLtIdfZ6EoSvR1fr-RZ6Ean4a7-G8qXhuh_c2gB4-zk4KtWSBnX8MDnIw9w?width=30&height=28&cropmode=none) in the toolbar.
* With the Python Console open, click the **Script Editor** icon ![Python Script Icon](https://wgcdwg.ch.files.1drv.com/y4m3xMbskv6TfnoYFm2ZWOu1EXBae9CZXVbGrFa0uVRreSRYUdX3AYOASqNv2pHCtxGWHqo6aF3ExR_Ee7KWv6MHhMArK4NHYISIw-rMR_m0s9Rk7Ha54r1FGkbtG3vM29_y4GWKXFdsbyWqSQBVKVLZG-5kbaNvO0mddrtvd7XyWErupMwgRlf44EmkgNVwTd0LwqDmiOPd0scESnrzz7mXg?width=26&height=28&cropmode=none) to open the scripting panel.
* Click on the **Open Scripts...** icon ![Folder Icon](https://wgdtqw.ch.files.1drv.com/y4mm4DTg_ULOsCGTjdTsRazqM9yhadsULOdXESyULyLHVaerDFaB_0zBlEx0cKjeIa5Qaq0PtOeaFayXhxVU06epvrSlGBtKO30k1bAjrYgL2nqOGrDMPeQSu_iW2QybSXncVaiV9huSGB2vfhgX8hXV7KaN4UtSAN17YGPZMDO136Gcd_zhseqEb4aCQvw30GzQETkq6fsz93iczVAIpTk2Q?width=26&height=23&cropmode=none) and navigate to the ``gis-master`` folder you unzipped earlier.
* Select the ``Resources\qgis_basemaps.py`` file and click **Open**.
* Click the **Run Scripts** icon ![Folder Icon](https://wgbuua.ch.files.1drv.com/y4m-T53ZcTSo-Q-bnaT_YNS0KoJ2KqybKYCMA9xVzfFTVckJLYJcq_GsEeW9zIzkbYbeusPvldIg70--iNVWX3tstZrjssz0gpR9UGLEklJv01DtSJaHa79cMblhVpCtX2WbllDA7uhlFd-1VVnlvqEyPrz7lIeJ-2RoxddOESXiqSs1X72ohZ9zsSktjgLfp2zftrzIbHNsjU9wHj5esfRVw?width=21&height=20&cropmode=none) to start the script.
* The script will run in the console panel and it will display ``>>>`` when it has finished running.

![QGIS Python Console](https://xtjwzg.ch.files.1drv.com/y4msHs8dzpPuK22RiiSMT6TGe3jf4zAxiOeD4yI8OkN9LiXIifxmgzdN1ARZ1DkJbUncvSOR6p2qoQF0WP6nWaiuJmlGCXu1YZq3jjFfz_ONNqHhRHFPQCqIcuE-9a-JJajqtqre_VF0gruiSwTN5sGmjidyU5S4s0Q_NyeFVyyf4mSnGBjNKW3gA9R0iBYE2drttfPuNQWlSmYVDzOTFyecg?width=1920&height=1080&cropmode=none)

***

* Expand the **XYZ Tiles** section in the QGIS Browser Panel.

![QGIS Browser Panel](https://wgaxia.ch.files.1drv.com/y4m1-TpqDXpejtvIAfrRdUgITAVtc4FXepDlhI8UYm9Kd2T_CGCq_aaAxnWGBgjtCpoVNrt9__XfEtX2LHL2vxF2au7RjKP7NVqffBYIpZVyxOYrWkQyLR5Y3QdgDiVwK7z0liISAWvqtjn9HsbBGxq83ybTl4g9u2lP2TOmCFsPjIjesk40_dsZ6fD9hsHTU3x2VR-pGXpdNHSfuXcHFxJiQ?width=493&height=466&cropmode=none)

* To add a Basemap, click and drag one to the **Layer Panel** or right click the Basemap and choose **Add selected layers to canvas**.

![QGIS Layer Panel](https://wgdmqa.ch.files.1drv.com/y4mdCGebtGQTU8JJRBEuqX4xKOEtL6h_yVxWG6KcUb8qNJ0p9ICU1mEySjtadHcDP37XG3-cIcOZ_cyXp8CThX7H5ukCLiri2_xuP92jypR2D8w7qMMDIuTKnEBjkya6Uhi5oer3y8kr-h4CAze5Yv2bRhOoUJiVWpUibqyOON54O8hfhqKYItkRrIjwGrf5Qkyy-MYQFwQrRTWaqhuDyHjNw?width=497&height=833&cropmode=none)

Now that you have the basemaps installed, lets [set up the transformation systems.](https://github.com/Andyjd86/gis/wiki/Setting-Up-Accurate-OSGB36-Coordinate-Transformations)
