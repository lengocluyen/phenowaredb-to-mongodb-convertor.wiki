> Welcome to the phenowaredb-to-mongodb-convertor wiki! This application is built for converting data in Postgres to MongoDB. We used Json schema for mapping the important data of the research on maize. We have a process for organizing and converting the relational database in Postgres to the documents in MongoDB. JSON is used as the news structure of the data.
We have 5 groups of important data:
+ ImageAnalysis

+ ImageAnalysisProcessing
`
>ImageAnalysisProcessing{
>	configuration {
>		provider: "phenowaredb",
>		imageAnalysisProcessingid: int
>		imageAnalysisProcessingname: string
>	}
>	validatedProcess: bool,
>	deletedProcess: bool,
>	description: string,
>	processingScript: binaire
>}
`
+ Image

+ CameraProfile

+ StationProfile

+ Watering

+ Weighing

+ PlantObservation
***