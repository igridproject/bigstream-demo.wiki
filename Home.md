BigStream Demotration Wiki
## BigStream Project
* [Project on GitHub](https://github.com/igridproject/node-bigstream)
* [Installation Guide](https://github.com/igridproject/node-bigstream/wiki/Installation-Guide)
* [BigStream On Docker](https://github.com/igridproject/bigstream-docker)
* [RBigStream](https://github.com/igridproject/Rbigstream)

## API Configuration
```
Control API :: http://demo-bs1.igridproject.info/bs1.2
Storage API :: http://demo-bs1.igridproject.info/bs1.2
```
Token :: generate at -> [http://demo-bs1.igridproject.info/token/](http://demo-bs1.igridproject.info/token/)

## HTTP Push Channel
* URL Pattern :: http://demo-bs1.igridproject.info/io/vo_name.appKey?key1=val1&key2=val2
* Example
  * Send msg=hello,name=kamron to vo `example` and appKey `ex01` 
```
GET :: http://demo-bs1.igridproject.info/io/example.ex01?msg=hello&name=kamron
```
## NB UDP Channel
* IP Address :: 203.185.71.24
* PORT :: 19150

## Tools & Utility
* BigStream Console :: [Download](http://www.igridproject.info/owncloud/index.php/s/IhFsygq1Xls7Up6)
* VirtualBox :: https://www.virtualbox.org/wiki/Downloads
* PostMan :: https://www.getpostman.com/apps
* Putty :: https://www.putty.org
* AIS NB_IOT Library :: https://github.com/AIS-DeviceInnovation/AIS_NB_BC95

## Resource URL
* Presentation :: [PDF](https://drive.google.com/file/d/18fGaD0lHpyGZj7wMIT40w4LdMxkOj5qY/view?usp=sharing)
* Storage Documentation :: [Read](https://docs.google.com/document/d/1yMsHnJAIxFWTyjCRJtWfJtHs-blxiNF6nvCUEKU4mJ8/edit?usp=sharing)
* Advance Installation :: [Read](https://docs.google.com/document/d/1enclfXP_IFKvOqN55E9zIlMEO8IyqZy2tOMm1AbCf9s/edit?usp=sharing)
* Access Control Guide :: [Read](https://docs.google.com/document/d/1beymfq19WWlyINL2KG4eVyihDY5oxocC0aN4PYdPxXk/edit?usp=sharing)
* DashBoard :: http://freeboard.igridproject.info
* Line Notify :: https://notify-bot.line.me/th/
* Open Weather API :: https://openweathermap.org
* TMD Radar :: http://weather.tmd.go.th