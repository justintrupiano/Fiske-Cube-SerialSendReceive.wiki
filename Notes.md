https://www.microcenter.com/product/605999/elitedesk-800-g1-sff-desktop-computer-(refurbished) <<< This is too large.

Intel NUC: https://www.neweggbusiness.com/Product/Product.aspx?Item=9B-56-102-179&ignorebbr=1&source=region&nm_mc=KNC-GoogleBiz-PC&cm_mmc=KNC-GoogleBiz-PC-_-pla-_-Barebone+Systems+-+Mini+%2F+Booksize-_-9B-56-102-179&gclid=CjwKEAjwlujnBRDl2teOp_veulQSJAC5bHgtYOP7J0y_5L1BirhBHa1cGJTG0ytB-RSSD44MGpyPQRoCaNbw_wcB&gclsrc=aw.ds

I'm not sure how we'll hook this up to the pc, but I like the idea of having a key fob for the Cube:
https://www.newegg.com/p/N82E16811999363?item=N82E16811999363&ignorebbr=1&source=region&nm_mc=knc-googleadwords-pc&cm_mmc=knc-googleadwords-pc-_-pla-_-accessories+-+case+%2f+rackmount-_-N82E16811999363&gclid=CjwKEAjwlujnBRDl2teOp_veulQSJAC5bHgt7ebM5p4Whxnp5VWu7YnyWcK3s_wzyDt0yQFZkjNoohoCgkrw_wcB&gclsrc=aw.ds

USB Hub:
https://www.newegg.com/wavlink-3074-usb/p/0J2-008P-00024?Description=usb%203%20hub&cm_re=usb_3_hub-_-9SIA6PF4WS1513-_-Product

Each LED will run at 0.02 watts at (255,255,255). 0.02 x 4096 = 81.92 
So two of these should be more than enough for power:
https://www.newegg.com/cooler-master-mwe-gold-550-full-modular-mpy-5501-afaag-us-550w/p/N82E16817171130


----------------------
Blake 5/25/19
https://stackoverflow.com/questions/45967872/how-to-setup-local-domain-in-local-network-that-everyone-can-see

Did a little research, and if we have a domain name (i.e. "FiskeCube.com"), we could set up an A record on a subdomain (i.e. "admin.FiskCube.com") that would redirect to the local IP when connected to the cube's Wifi network.  If you weren't connected to that network you would just get a "Cannot Connect" page. This would remove needing to remember IP addresses

Processing scripts could just be ran through os.system('PROCESSING_SCRIPT') calls, so actually processing the images might not be that bad.  I'll need to get that code from Justin, because it doesn't seem to be in the repo.  
^TODO
1. Build basic HTML template for page (Ask for designer?)
2. Get page to take images and store them as variables
3. Send variables to Processing with os.system(), return processed animations 
4. Either return animation to user on page, or auto-send to animations folder. (offer the choice?)
5. Refresh image list in main Cube loop (We should do this anyways)

PixelPusher microcontroller
http://www.heroicrobotics.com/products/pixelpusher