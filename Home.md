# Welcome to the chino-valley-ranchers wiki!

This guide will show you how to edit the Chino Valley Ranchers site and use the live-editor features.

## Things to keep in mind

This site is a statically generated website so even though your changes will show up in real-time when in **Edit** mode the non Edit mode version of the site (what the users see) will be a minute or so behind. This is because any change/addition you make has to be rendered and ran through a build script which will generate the corresponding static html webpages. If a change you made doesn't show up right away just give it a few minutes and check again, you can also check the build status in the Vercel dashboard, a yellow light means the site is still building and a green light means everything should be good to go.

## Admin/Edit Mode

To enter the Admin Panel/Edit mode you can visit the following URL on the **Development site**
[https://chino-valley-ranchers.vercel.app/cvr-admin](https://chino-valley-ranchers.vercel.app/cvr-admin) and click on the edit site button

![](https://github.com/mschlosser22/chino-valley-ranchers/blob/main/public/images/markuphero-1zAyrk5XLYQfAv9JmplQ.png)

_**Note: Only people who we have added to this repo will be able to make any edits to the website.**_

_**Note: If you are having issues getting the admin menus to pull up try right clicking anywhere in /crv-admin -> inspect -> right click the refresh button next to the url bar-> select empty cache and hard reload -> login again**_

You should only be able to login and make changes using the above development website.

Once built (automatic after changes are saved) the changes will then show up on the **Production** version of the website ([https://www.chinovalleyranchers.com/](https://www.chinovalleyranchers.com/))
