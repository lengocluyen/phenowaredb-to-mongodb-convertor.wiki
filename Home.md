Welcome to the phenowaredb-to-mongodb-convertor wiki! This application is built for converting data in Postgres to MongoDB. We used Json schema for mapping the important data of the research on maize. We have a process for organizing and converting the relational database in Postgres to the documents in MongoDB. JSON is used as the news structure of the data.
We have 5 groups of important data:
+ Study

+ Plant

+ Image

+ Watering

+ Weighing
The data are saved in two table: WeightingResults and WeightProfiles
![WeightingResults](http://i1058.photobucket.com/albums/t418/lengocluyen/Screenshot%20from%202015-06-23%20110729_zpspycoatvk.png)
![WeightingProfiles](http://i1058.photobucket.com/albums/t418/lengocluyen/Screenshot%20from%202015-06-23%20110758_zpsuslyj85o.png)
The structure of schema json for the data Weighting:
![JSON Schema Weighing](http://i1058.photobucket.com/albums/t418/lengocluyen/Screenshot%20from%202015-06-23%20151959_zpsgh6shsdk.png)
