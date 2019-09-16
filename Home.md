# myAlexa: Voice Controlled Robot Hand to Interpret Sign Language

Artificial intelligence is getting too smart, how dangerous can this be in the future? The topic of what AI can do in the future has been a huge concern for people over the last few years, however what if it can be used for the benefit of deaf people?

I integrated Amazon Alexa into LabVIEW for the first time, in order to control a robot hand converting speech into sign language. It can display numbers, letters and sequence of letters (words). Using a robot hand with more motors to control the elbow and wrist this can be extended to convert full sentences into sign language. Making it much easier to communicate with people experiencing hearing difficulties. To understand more check out my [video](https://www.youtube.com/watch?v=JW4hO6jqNvI).

## A Bit About the Developer

My Name is [Nour Elghazawy](https://www.linkedin.com/in/nour-elghazawy-3a70a014a/) and at the time I did this project I was doing my Industrial Placement at National Instruments. I am studying Mechatronics Engineering at the University of Manchester and I finished this project in one week. Working on the project improved my LabVIEW skills which made it easier to become a Certified LabVIEW Developer. It did also improve my skills in other programming languages such as Python and JSON;

if you have any questions or feedback, feel free to reach out on [LinkedIn](https://www.linkedin.com/in/nour-elghazawy-3a70a014a/).

## Why this project?

Speech detection can be very useful to be integrated into your project, from your personal assistant to robotic system and even smart homes. Implementing the whole Artificial Intelligence platform from the start can take a long time even after doing so, the quality of the system is will depend on the number of samples used to train the algorithm. Therefore I did this proof of concept for integrating the already built speech detection Algorithm by Amazon Alexa into LabVIEW. This allows you to control ANYTHING in LabVIEW just with your voice!

This was demonstrated with a voice controlled robot hand to convert speech into sign language, which can be a first step to allow all of us to communicate in sign language with deaf people.

![](https://github.com/nourelghazawy/LabVIEW-and-Amazon-Alexa-Integration/blob/master/System%20Overview.png)

Intents and Slots were used on Alexa to interpret what you would say, for example if you want to open finger number 1, we have an intent called robotfingerstate this intent has utterances which is what you would say to Alexa. The utterances have slots which are variables inside of the utterances. The utterances can be like "Open finger number one" and on the Amazon Cloud this will be "{State} finger number {Number}". Where {State} and {Number} are slots. State can be either Open or Close. The Number slot represents which finger is being used. It can be 1,2,3,4 or 5. So, you can say open finger number 1. close finger number 1, open finger number 2 and so on. All of these utterances will trigger the same intent.

If I said anything which corresponds to an intent, my Lambda Function will be triggered. Lambda is like the brain on the Amazon side. It will know which intent triggered it and put a message in the SQS Queue based on the intent and slot. For example if the user said open finger number 1. The message will be onefingerstate,open,1.

LabVIEW has a Queued Message Handler architecture. It reads the message from the SQS Queue, decodes it and update a Network Published Shared Variable on the Real Time of the myRIO, which controls the Motors of the hand.

## Hardware

1. myRIO
2. 3D Printed Robot Hand with 5  H-King HK15298
3. Power Supply This one has a maximum of 3A which isn't the best for the torque needed to drive the 5 motors simultaneously therefore a power supply with higher Power would be better.
4. Amazon Echo Dot however it's not needed. You can send the commands from the Alexa Developer Console.
 

## Software

1. LabVIEW 2018
2. LabVIEW Real Time 2018
3. myRIO toolkit
4. LabVIEW Cloud Toolkit for AWS by NI

## How to use the code?
1. You need to create AWS account, follow the steps in "Create An AWS Account" in this [document](https://www.scribd.com/document/374021453/Ni-Intern-Demo-Labview-Aws).
2. Get your Access key ID and your AWS Secret Key, follow the steps in section "SETUP SECURITY AND ACCESS CREDENTIALS" in the same [document](https://www.scribd.com/document/374021453/Ni-Intern-Demo-Labview-Aws).
3. Create a Standard Amazon SQS Queue, this Queue will have the messages from our Lambda Function into LabVIEW. Follow the steps in the "CREATE QUEUE IN AWS SQS" section in the same [document](https://www.scribd.com/document/374021453/Ni-Intern-Demo-Labview-Aws). Record the ARN and name of the Queue.

Create Lambda Function:

1. Go to [AWS Management Console](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Fnc2%3Dh_ct%26region%3Dus-east-1%26src%3Dheader-signin%26state%3DhashArgs%2523%26isauthcode%3Dtrue&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fhomepage&forceMobileApp=0).
2. Login with your AWS account created in step one, and under AWS services search for Lambda.
3. Once you are in the AWS Lambda Service press on Create Function.
4. Choose Author From Scratch, Specify your Function name LabVIEW and your runtime to be Python 3.6.
5. Under Permissions Expand "Choose or create an execution role".
6. Choose "Use an existing role".
7. Now under Existing role choose lambda_basic_execution.
8. Press Create Function.
9. Under the Function code Remove any code in the lambda_function.py, then copy and paste what's in the Python Code text file in the attachment.
10. In the code specify your Access Key, Security Key and Region from step 2.
11. In line 6 change the queue_url, to the ARN Specified in step 3
12. In line 8 change the QueueName to the name specified in step 3.
13. Specify lambda_function.lambda_handler as the name of the Handler and Save.

Create Alexa Skill
1. First Create an [Alexa Developer Console](https://www.amazon.com/ap/signin?clientContext=259-1823369-2462851&openid.return_to=https%3A%2F%2Fdeveloper.amazon.com%2Fsettings%2Fconsole%2Fregistration%2Fnextstep&openid.identity=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&openid.assoc_handle=mas_dev_portal&openid.mode=checkid_setup&marketPlaceId=ATVPDKIKX0DER&openid.claimed_id=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&pageId=amzn_developer_portal&openid.ns=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0&siteState=clientContext%3D139-2171054-7581705%2CsourceUrl%3Dhttps%253A%252F%252Fdeveloper.amazon.com%252Fsettings%252Fconsole%252Fregistration%252Fnextstep%2Csignature%3DEYU9sQlaqdFoby2oniuqpbUbPrMj3D&language=en_US).
2. In the Alexa Developer Console press on Create Skill.
3. Specify a Name like Robot_Hand then choose custom skill and provision your own, then on the top right Create Skill.
4. Choose the Start from scratch template.
5. In the JSON Editor delete everything in the editor. Copy and paste what's in the JSON code text file attached. Then Save Model.
6. Choose End Point, Select AWS Lambda ARN, record your Alexa Skill ID (you will use this in your Lambda Function).
7. Now Go back to your Lambda function created previously to link it with this skill.
8. In the Designer Tab Choose Alexa Skills Kit, this says that you want the skill to be able to trigger this function.
9. In the skills ID put your Alexa Skills ID then press add and Save.
10. On the top right of the page you should have the ARN of your Lambda function (Record this), you will use it in step 12.
11. Go back to your Alexa Developer Console End Point Tab.
12. Put your Lambda ARN in the Default Region, then Save End Point.
13. Go to the Invocation Name, this is how you will open your Alexa Project for instance if it's robot hand you will say Alexa open Robot Hand.
14. In the top Save and Build Model.
15. From the top go to the Test Window, Choose "Development" instead of "Off" next to "Test is disabled" for this skill.

Now go to LabVIEW and open the Project attached
1. In the main VI under the PC target, Put your credentials and the SQS name.
2. Run the RT VI. (if you are just looking to connect Alexa to LabVIEW, remove all Network published shared variables from the project)
3. Run the PC VI.
4. From the Test Window in Alexa developer console put the instruction Open robot hand to open your project.
5. Put the instruction Display number one.
6. See the message in your PC VI.
