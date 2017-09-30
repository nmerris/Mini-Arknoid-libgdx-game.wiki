I decided to use Google's GSON to load level data.  This allowed me to easily convert JSON file data to plain old Java objects... very cool!  Each Brick is modeled by a single line in the file.. you just need to specify it's position, toughness, bonus item (or not), etc.  My LevelLoader class takes care of the rest.

Below: JSON file contents for test level 999
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506776613/Screenshot_from_2017-09-30_09-02-41_nph4a3.png)

Below: my Brick class
![](https://res.cloudinary.com/umechan-cloud/image/upload/v1506776726/Screenshot_from_2017-09-30_09-01-36_fosyk0.png)