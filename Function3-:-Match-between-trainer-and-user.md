## One-on-one with trainers
![image](https://user-images.githubusercontent.com/27857543/172057018-2b18d173-c79b-4f46-aa26-3bf0fbcd6c7b.png)  
For such one-to-one matching, we are thinking of a way to match applications like '숨은고수' or '김과외'.
In the case of '숨은고수', you can find a master in the field you need and put in your inquiry, and in the case of '김과외', tutors and students can find matching partners in both directions. As such, we plan to make it interactive for trainers and users. If you use the bulletin board window to register a job posting so that you can find the other person you need, you can see the job posting and contact each other to coordinate their opinions and then match them. It's possible.

## Send user diet information
![image](https://user-images.githubusercontent.com/27857543/172056973-a5b0abd5-eb1a-45c4-8735-f652213b13cf.png)  
For calorie analysis, first record food and record your diet. Analyze the images taken for food classification and quantity estimation. In this case, we plan to use an image dataset to perform object detection to identify food in a photo using yolo, and to classify food using CNN or Densenet to identify what kind of food the object is. After that, the analyzed result value is submitted to the database server to derive calorie and nutritional content information for food intake. The additionally analyzed result values ​​are submitted to the database server to derive calorie and nutritional content information for food intake. Each customized information is submitted from the database server to the Android app server to finally provide services to the user and deliver the user's information to the trainer.

## Feedback from the trainer
![image](https://user-images.githubusercontent.com/27857543/172057132-c833d8ed-a733-4ccf-b1c3-75f6e5987115.png)  
By using node.js and socket.io or Firebase, the user's information, diet, and exercise performance are transmitted to the trainer, and the trainer's feedback and coaching are sent to the user so that they can chat with the related contents.