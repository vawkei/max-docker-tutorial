The default command that runs when the container starts.
It launches your Node.js server.
"node" is the program, "server.js" is your main file.


👇👇.================ when i ran docker build .================👇👇
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker build .
[+] Building 146.2s (9/9) FINISHED                                         docker:default
 => [internal] load build definition from Dockerfile                                 0.1s
 => => transferring dockerfile: 157B                                                 0.0s 
 => [internal] load metadata for docker.io/library/node:latest                       6.6s 
 => [internal] load .dockerignore                                                    0.1s
 => => transferring context: 2B                                                      0.0s 
 => [1/4] FROM docker.io/library/node:latest@sha256:0b1fad950f54a1d6f9e8e580205c1  124.7s 
 => => resolve docker.io/library/node:latest@sha256:0b1fad950f54a1d6f9e8e580205c157  0.0s
 => => sha256:0b1fad950f54a1d6f9e8e580205c157b43315d2c4231c3a0b7813 5.14kB / 5.14kB  0.0s 
 => => sha256:5cdc8ed4f59b12fd00bf3cf863adeb51841e9c215f3d2b03842d7 6.75kB / 6.75kB  0.0s 
 => => sha256:5d93aea697980315f27f81c68582d14f63dd3579c2d3a27dc4 48.48MB / 48.48MB  13.1s 
 => => sha256:260d5cf808df32b294d6eb34f31fef285b2e7fdc0986989517607 2.49kB / 2.49kB  0.0s 
 => => sha256:bb445e472b1bad54f5a28edd51b11aec79eca8513394866a26 24.03MB / 24.03MB  43.5s 
 => => sha256:2123190679e81d983648da92f1bb9ddc74383512edb00ad64 64.40MB / 64.40MB  102.4s 
 => => sha256:32885a2b0a589e832bf6b250bd35a528b268360f166af2cd 211.45MB / 211.45MB  94.8s 
 => => extracting sha256:5d93aea697980315f27f81c68582d14f63dd3579c2d3a27dc495a58827  4.4s 
 => => sha256:d12117b46e66d25e585fad6bb9cb05ab0cedfff0a9cf634b7d0b 3.32kB / 3.32kB  44.4s 
 => => extracting sha256:bb445e472b1bad54f5a28edd51b11aec79eca8513394866a261891be9d  1.1s 
 => => sha256:1c036b4ac03eae628080e4b172cbddc4f169887aebe81b1d9 56.16MB / 56.16MB  108.2s 
 => => sha256:a9521666e9d84e13efe850468f5c3be3e068522ff9e8b9ba2158 1.25MB / 1.25MB  95.7s 
 => => sha256:d56bd99507f882da74ece6b9f7c4aeee969118df49d83e47a3de4439 446B / 446B  96.3s 
 => => extracting sha256:2123190679e81d983648da92f1bb9ddc74383512edb00ad64f93d24d00  5.9s 
 => => extracting sha256:32885a2b0a589e832bf6b250bd35a528b268360f166af2cd7094d3a14  10.9s 
 => => extracting sha256:d12117b46e66d25e585fad6bb9cb05ab0cedfff0a9cf634b7d0bb4a6fe  0.0s 
 => => extracting sha256:1c036b4ac03eae628080e4b172cbddc4f169887aebe81b1d979fcca796  4.5s 
 => => extracting sha256:a9521666e9d84e13efe850468f5c3be3e068522ff9e8b9ba2158707f69  0.1s 
 => => extracting sha256:d56bd99507f882da74ece6b9f7c4aeee969118df49d83e47a3de443998  0.0s 
 => [internal] load build context                                                    0.1s 
 => => transferring context: 2.09kB                                                  0.0s 
 => [2/4] WORKDIR /app                                                               0.7s 
 => [3/4] COPY . /app                                                                0.1s 
 => [4/4] RUN npm install                                                           13.5s 
 => exporting to image                                                               0.4s 
 => => exporting layers                                                              0.3s 
 => => writing image sha256:2a7331e589bbec2d2eed45dbd5b0d647bdb1e58e82a4e9ec8da91a7  0.0s 
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$


docker run 2a7331e589bb

voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker run -p 3000:80 2a7331e589bb

voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED              STATUS              PORTS                  NAMES
a0e144247286   2a7331e589bb   "docker-entrypoint.s…"   About a minute ago   Up About a minute   0.0.0.0:3000->80/tcp   admiring_black



docker push vawkei/max-course-goals
docker tag 2a7331e589bb vawkei/max-course-goals











voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker push vawkei/max-course-goals
Using default tag: latest
The push refers to repository [docker.io/vawkei/max-course-goals]
An image does not exist locally with the tag: vawkei/max-course-goals
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker images
REPOSITORY                  TAG              IMAGE ID       CREATED        SIZE
<none>                      <none>           2a7331e589bb   34 hours ago   1.14GB
techworldwithnana/youtube   linux-tutorial   c3298498a391   9 months ago   177MB
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker tag 2a7331e589bb vawkei/max-course-goals
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker i
mages
REPOSITORY                  TAG              IMAGE ID       CREATED        SIZE
vawkei/max-course-goals     latest           2a7331e589bb   34 hours ago   1.14GB
techworldwithnana/youtube   linux-tutorial   c3298498a391   9 months ago   177MB
<!-- voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker p
ush vawkei/max-course-goals -->
Using default tag: latest
The push refers to repository [docker.io/vawkei/max-course-goals]
d24ef97ee804: Preparing                                                                                   
9afd9b463f83: Preparing                                                                                   
fed17899905d: Preparing                                                                                   
e00216232c40: Preparing                                                                                   
16bfcce1fc7b: Preparing                                                                                   
efa954c46013: Waiting                                                                                     
c394f94d86b6: Waiting                                                                                     
936377d4729d: Waiting                                                                                     
c1495800e032: Waiting                                                                                     
dcf88563f34e: Waiting                                                                                     
e7278a7fd0ae: Waiting                                                                                     
denied: requested access to the resource is denied
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ 


voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker l
ogin

USING WEB-BASED LOGIN
To sign in with credentials on the command line, use 'docker login -u <username>'

Your one-time device confirmation code is: WXPX-QBLJ
Press ENTER to open your browser or submit your device code here: https://login.docker.com/activate       

Waiting for authentication in the browser…
Login Succeeded
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ 





# Push to Docker Hub Successful:
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker push vawkei/max-course-goals
Using default tag: latest
The push refers to repository [docker.io/vawkei/max-course-goals]
d24ef97ee804: Pushed
9afd9b463f83: Pushed
fed17899905d: Pushed
e00216232c40: Mounted from library/node
16bfcce1fc7b: Mounted from library/node
efa954c46013: Mounted from library/node
c394f94d86b6: Mounted from library/node
936377d4729d: Mounted from library/node
c1495800e032: Mounted from library/node
dcf88563f34e: Mounted from library/node
e7278a7fd0ae: Mounted from library/node
latest: digest: sha256:f887ed7ef0e7bc47132ef02be0f58ca981656c86a86d0c7b354042692896e04f size: 2629
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ 

# Logout:
voke@DESKTOP-V2F6S90:/mnt/c/Users/Voke Sokoh/Documents/visual_testing/maximillian-docker/lesson2$ docker l
ogout
Removing login credentials for https://index.docker.io/v1/