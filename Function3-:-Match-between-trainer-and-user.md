## One-on-one with trainers
![image](https://user-images.githubusercontent.com/27857543/172057018-2b18d173-c79b-4f46-aa26-3bf0fbcd6c7b.png)  
For such one-to-one matching, we are thinking of a way to match applications like '숨은고수' or '김과외'.
In the case of '숨은고수', you can find a master in the field you need and put in your inquiry, and in the case of '김과외', tutors and students can find matching partners in both directions. As such, we plan to make it interactive for trainers and users. If you use the bulletin board window to register a job posting so that you can find the other person you need, you can see the job posting and contact each other to coordinate their opinions and then match them. It's possible.

## Measure the calories in your food.
![image](https://user-images.githubusercontent.com/27857543/172056973-a5b0abd5-eb1a-45c4-8735-f652213b13cf.png)  
For calorie analysis, first take a picture of the food and record the calories. Analyze captured images for food classification and quantity calculation. In this case, we used a CNN model to classify food using an image dataset to identify what food an object is. In addition, to estimate the amount of food, the depth map and point cloud are created using the Depth Estimation Network and the volume is calculated. Calculate the number of calories per gram entered and the calculated volume, and save the analyzed results to the database server. It is transmitted from the database server to the Android app server to finally provide services to the user and store the user's information in the database.

Learning Model : InceptionV3 model use

![image](https://github.com/Blue-hyeon/Fooching/assets/27857543/9e8dd24e-7e12-4f91-a085-c169b8fcffcd)

![image](https://github.com/Blue-hyeon/Fooching/assets/27857543/f28ae415-f4df-4d31-b5d4-b335679067da)

Result : set batch_size to 64 and epochs to 14, and the accuracy was 80%. There are a total of 18 types of food that can be distinguished, and the type is 'Galbitang', 'Gamjatang', 'Gomtang_Seolleongtang', 'Gwamegi', 'Kimchi Stew', 'Chicken Gyejang', 'Dongtae Stew', 'Doenjang Jjigae', 'Maeuntang', 'Samgyetang', 'Soft Tofu Stew', 'Seasoned Chicken', 'Salted Fish', 'Chueotang', 'Kongjaban', 'Pyeonyuk', 'pizza', 'fried chicken'.

![image](https://github.com/Blue-hyeon/Fooching/assets/27857543/bda18213-2119-49f4-b796-418be8df6988)
Volume Estimation work flow
Create depth map and point cloud using Depth Estimation Network.
Volume calculation using segmentation network and generated point cloud



## Feedback from the trainer
![image](https://user-images.githubusercontent.com/27857543/172057132-c833d8ed-a733-4ccf-b1c3-75f6e5987115.png) 
If the 1-on-1 match with the trainer above is successful, chatting with the trainer is automatically possible.
 
By using node.js and socket.io or Firebase, the user's information, diet, and exercise performance are transmitted to the trainer, and the trainer's feedback and coaching are sent to the user so that they can chat with the related contents.
![캡처](https://github.com/Blue-hyeon/Fooching/assets/64238390/2f4a5e29-f64a-4285-9958-a91f20f84a2d)


In the chat room, you can send text and images. The images are stored in Firebase in the form of binary numbers when saved and converted back to images when transmitted. In addition, the photo upload function is added in this chat room to enable smooth communication between members and trainers. This photo allows the trainer to see the updated in-body photos of the members.
