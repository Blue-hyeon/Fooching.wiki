## Direct user input
We will provide a form for members to fill out information. In the form, you will fill out InBody's information and other discomforts in your body (such as herniated disc, disease). Based on this information, you will proceed with counseling and management with the trainer. These information items need to be updated in a period of about one month.

## Automatic input using OCR
Members can fill out this information themselves, but through OCR technology, the user will take a picture of the InBody result sheet and it will be automatically filled in. Here, sufficient information is provided to the trainer only with the picture of the InBody result sheet, but the reason for storing data using OCR is to make predictions possible on their own without a trainer through modeling that predicts with the collected data.
We plan to use the OCR API or Tesseract OCR provided by Kakao Vision to store the data in the InBody result sheet according to the form.
Based on this registered form, we plan to store and manage member information in the database.
Based on the member information stored in the database, trainers can check the member information in the form of a list view.
In order to display user-defined data in the listview, use the adapter to bring the data to be displayed on the item to the database and define it, and then specify it in the ListView after creating the Adapter.

## Provides map function to locate in-body machines
We plan to add a function to check where InBody can be used.
As a result of our research, there are many places where you can use InBody for free, such as public health centers, community centers, national health insurance public health promotion centers, and some gyms.
We plan to provide a map so that members can find a place when they need an InBody measurement so they can search through it.
The location finding function is planned to use the Kakao Map API.
You can use the functions of search, directions, and display of the current location by connecting to the kakao map app using the URL scheme provided by the API in the app.