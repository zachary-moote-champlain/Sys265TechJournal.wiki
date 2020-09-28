# Challenges
## Really the only challenge I ran into was getting the domain admins group added to the sudoers file.
## I referred to https://unix.stackexchange.com/questions/495642/add-domain-admins-group-in-sudo-users
## and tried adding the line: %domain\ admins ALL=(ALL) ALL
## which unfortunately didn't work, so I then looked at https://derflounder.wordpress.com/2012/12/14/adding-ad-domain-groups-to-etcsudoers/
## which said to do %DOMAIN\\DOMAIN\ GROUP\ NAME\ WITH\ SPACES\ ALL=(ALL) ALL
## So I followed that format instead, and did %ZACHARY\\Domain\ Admins ALL=(ALL) ALL which was successful!
## My only question would be, despite being joined to the domain (zachary.local), why was I required to put %ZACHARY\\ at the front?
## But I realize now that the sudoers file has no way of knowing I meant for it to search on the domain, I believe it assumed I was asking
## for a local group with the name Domain Admins. But also, I realize it may have also been case-sensitive because I had to do 
## Domain\ Admins and not domain\ admins

# Deliverable 1
![centos8_deliverable1_moote](https://user-images.githubusercontent.com/55714414/94483853-8789fc00-01a9-11eb-90f1-646e4c90109e.png)

# Deliverable 2
![centos8_deliverable2_moote](https://user-images.githubusercontent.com/55714414/94483854-88229280-01a9-11eb-89e4-be0bf38293ee.png)

# Deliverable 3
![centos8_deliverable3_moote](https://user-images.githubusercontent.com/55714414/94483857-88229280-01a9-11eb-919f-59a1af6d9fc5.png)

# Deliverable 4
![centos8_deliverable4_moote](https://user-images.githubusercontent.com/55714414/94483858-88bb2900-01a9-11eb-9843-9972020ba0c2.png)

# Deliverable 5
![centos8_deliverable5_moote](https://user-images.githubusercontent.com/55714414/94483859-88bb2900-01a9-11eb-92f6-79df54fa2655.png)
