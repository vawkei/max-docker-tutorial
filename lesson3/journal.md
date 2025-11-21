# building the image:

voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson3$ docker b
uild --tag feedback-node .
[+] Building 1388.1s (10/10) FINISHED                                                      docker:default 
 => [internal] load build definition from Dockerfile                                                 0.1s 
 => => transferring dockerfile: 235B                                                                 0.0s 
 => [internal] load metadata for docker.io/library/node:14                                           9.4s 
 => [internal] load .dockerignore                                                                    0.1s 
 => => transferring context: 2B                                                                      0.0s 
 => [1/5] FROM docker.io/library/node:14@sha256:a158d3b9b4e3fa813fa6c8c590b8f0a860e015ad4e59bbce  1360.1s 
 => => resolve docker.io/library/node:14@sha256:a158d3b9b4e3fa813fa6c8c590b8f0a860e015ad4e59bbce574  0.0s 
 => => sha256:1d12470fa662a2a5cb50378dcdc8ea228c1735747db410bbefb8e2d9144b5452 7.51kB / 7.51kB       0.0s
 => => sha256:3d2201bd995cccf12851a50820de03d34a17011dcbb9ac9fdf3a50c952cbb131 10.00MB / 10.00MB    47.4s
 => => sha256:a158d3b9b4e3fa813fa6c8c590b8f0a860e015ad4e59bbce5744d2f6fd8461aa 776B / 776B           0.0s
 => => sha256:2cafa3fbb0b6529ee4726b4f599ec27ee557ea3dea7019182323b3779959927f 2.21kB / 2.21kB       0.0s
 => => sha256:2ff1d7c41c74a25258bfa6f0b8adb0a727f84518f55f65ca845ebc747976c408 50.45MB / 50.45MB  1333.0s
 => => sha256:b253aeafeaa7e0671bb60008df01de101a38a045ff7bc656e3b0fbfc7c05cca5 7.86MB / 7.86MB     138.7s
 => => sha256:1de76e268b103d05fa8960e0f77951ff54b912b63429c34f5d6adfd09f5f9ee2 51.88MB / 51.88MB   443.4s
 => => sha256:d9a8df5894511ce28a05e2925a75e8a4acbd0634c39ad734fdfba8e23d1b156 191.85MB / 191.85MB  858.3s 
 => => sha256:6f51ee005deac0d99898e41b8ce60ebf250ebe1a31a0b03f613aec6bbc9b83d8 4.19kB / 4.19kB     450.5s 
 => => sha256:5f32ed3c3f278edda4fc571c880b5277355a29ae8f52b52cdf865f058378a590 35.24MB / 35.24MB   595.2s 
 => => sha256:0c8cc2f24a4dcb64e602e086fc9446b0a541e8acd9ad72d2e90df3ba22f158b3 2.29MB / 2.29MB     604.1s 
 => => sha256:0d27a8e861329007574c6766fba946d48e20d2c8e964e873de352603f22c4ceb 450B / 450B         605.3s 
 => => extracting sha256:2ff1d7c41c74a25258bfa6f0b8adb0a727f84518f55f65ca845ebc747976c408            4.2s 
 => => extracting sha256:b253aeafeaa7e0671bb60008df01de101a38a045ff7bc656e3b0fbfc7c05cca5            0.5s 
 => => extracting sha256:3d2201bd995cccf12851a50820de03d34a17011dcbb9ac9fdf3a50c952cbb131            0.4s 
 => => extracting sha256:1de76e268b103d05fa8960e0f77951ff54b912b63429c34f5d6adfd09f5f9ee2            0.0s 
 => => extracting sha256:d9a8df5894511ce28a05e2925a75e8a4acbd0634c39ad734fdfba8e23d1b1569           18.1s 
 => => extracting sha256:6f51ee005deac0d99898e41b8ce60ebf250ebe1a31a0b03f613aec6bbc9b83d8            0.0s 
 => => extracting sha256:5f32ed3c3f278edda4fc571c880b5277355a29ae8f52b52cdf865f058378a590            3.6s 
 => => extracting sha256:0c8cc2f24a4dcb64e602e086fc9446b0a541e8acd9ad72d2e90df3ba22f158b3            0.1s 
 => => extracting sha256:0d27a8e861329007574c6766fba946d48e20d2c8e964e873de352603f22c4ceb            0.0s 
 => [internal] load build context                                                                    0.1s 
 => => transferring context: 4.33kB                                                                  0.1s 
 => [2/5] WORKDIR /app                                                                               1.6s 
 => [3/5] COPY package.json /app/                                                                    0.1s 
 => [4/5] RUN npm install                                                                           16.4s 
 => [5/5] COPY . /app/                                                                               0.1s 
 => exporting to image                                                                               0.2s 
 => => exporting layers                                                                              0.2s 
 => => writing image sha256:5a1e89934f4816262a92fbd0dd2ed847b0cb7ad92bd5d07245afe64658219bfd         0.0s 
 => => naming to docker.io/library/feedback-node                                                     0.0s 
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson3$ 



repositoryname: feedback-node
Image id: d3a6b4aaf90b

"C:\Users\Voke Sokoh\Documents\visual_testing\maximillian-docker\lesson3"

# named volume:
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson3$ docker r
un -p 3000:80 -v feedback:/app/feedback 2b81f997be7e
# named volume and Bind Mount:
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing$ docker run -p 3000:80 -v feedback:/app/feedback -v /mnt/c/Users/Voke\ Sokoh/Documents/visual_testing/maximillian-docker/lesson3:/app -v /app/node_modules 12b630656717
# wsl2 with nodemon:
***On windows for nodemon to work especially when using wsl2, we have to store our project and its files directly in the linux file system and not our regular windows file system  ***
```bash
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson3$ cd ~    
voke@DESKTOP-V2F6S90:~$ pwd
/home/voke
voke@DESKTOP-V2F6S90:~$ mkdir -p ~/dockerProjects
voke@DESKTOP-V2F6S90:~$ pwd
/home/voke
voke@DESKTOP-V2F6S90:~$ cp -r "/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson3" ~/dockerProjects/
voke@DESKTOP-V2F6S90:~$ cd dockerProjects/lesson3/
voke@DESKTOP-V2F6S90:~/dockerProjects/lesson3$ ls
Dockerfile  feedback  journal.md  node_modules  package.json  pages  public  server.js  temp
voke@DESKTOP-V2F6S90:~/dockerProjects/lesson3$ docker run -p 3000:80 -v feedback:/app/feedback -v ~/dockerProjects/lesson3:/app -v /app/node_modules d3a6b4aaf90b

# or

voke@DESKTOP-V2F6S90:~/dockerProjects/lesson3$ docker run -p 3000:80 -v feedback:/app/feedback -v ~/dockerProjects/lesson3:/app:ro -v /app/node_modules -v /app/temp 12b630656717
```
# To create a new project from voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing:

```bash
cd ~/dockerProjects
```
Explanation:

~ → your WSL home directory (/home/voke)
dockerProjects → the folder you created

```bash
pwd
```
You should see:
```bash
/home/voke/dockerProjects
```
Step 2 — Create a new lesson folder (lesson4)

```bash
mkdir lesson4
```
Step 3 — Move into the new lesson folder:
```bash
cd lesson4
```
# env:
```bash
voke@DESKTOP-V2F6S90:~/dockerProjects/lesson3$ docker run -p 3000:80 -v feedback:/app/feedback -v ~/dockerProjects/lesson3:/app:ro -v /app/node_modules -v /app/temp --env NODE_ENV=development 12b630656717
```

# running with a .env file:
***i had to create a .env file in the linux path area using nano .env***

```bash
voke@DESKTOP-V2F6S90:~/dockerProjects/lesson3$ docker run -p 3000:80 -v feedback:/app/feedback -v ~/dockerProjects/lesson3:/app:ro -v /app/node_modules -v /app/temp --env-file ./.env 12b630656717
```
