![NAPyF Logo](https://github.com/greenfructose/NAPyF/blob/main/global_static/images/NAPyF-Alpha.png)
# Welcome to the NAPyF wiki!

Turtorial will be made as I develop, mainly so that I can remeber how this all works.

## Begin Here
### Install

Prerequisites:
Python 3.9 or higher,
Pip 21.1.2 or higher,
I reccomend using a virtual environment.

1. Clone into the repo
`git clone https://github.com/greenfructose/NAPyF.git`
2. CD into NAPyF directory
`cd NAPyF`
3. Install Requirements
`pip install -r requirements.txt`
4. Run the setup script with createadmin flag to create a superuser
`python Setup.py --createadmin`
Run the server with the default app
`python begin.py -r`

### Add Apps
1. Run begin.py with -n flag for new app, must include name of app
`python begin.py -n <name_of_app>`
2. Setup [routes](https://github.com/greenfructose/NAPyF/wiki/Routes) and write the request functions.
3. In ActiveApps.py, import your app and add to ACTIVE_APPS to allow route registration

### Delete Apps
1. Run begin.py with -k flag for new app, must include name of app
`python begin.py -k <name_of_app>`
