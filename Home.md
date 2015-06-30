> Welcome to the phenowaredb-to-mongodb-convertor wiki! This application is built for converting data in Postgres to MongoDB. We used Json schema for mapping the important data of the research on maize. We have a process for organizing and converting the relational database in Postgres to the documents in MongoDB. JSON is used as the news structure of the data.
We have 5 groups of important data:
+ ImageAnalysis
> ImageAnalysis{
	configuration:{
		provider: "phenowaredb",
		resultid: int,
		studyname: string,
		taskid: int,
		plantid: int,
		imgguid: uuid,
		rootpath: string,
		subfolder: string,
		binarysubfolder: string,
		nextLocation:{
			lane: int,
			rank: int,
			level: int		
		}		
	}
	data:{
		scale:{
			x: {
				value: numeric,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			},
			y:{
				value: numeric,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}
		},
		parallelBoudingBox:{
			x1: {
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			},
			x2:{
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}
			area:{
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}
		},
		nonParallelBoudingBox:{
			x1: {
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			},
			x2:{
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}
			area:{
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}
		}
		centerofmass:{
			x: {
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			},
			y:{
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}	
		}
		leafArea: {
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			},
		height: {
				value: integer,
				unity: string,
				type: "computed",
				confidence: "unspecified"	
			}
	}
	binaryImageName: uuid,
	binaryImagePath: string,
	userValidation: bool,
	isReprocessing: bool,
	imageAnalysisProccessing: int,
	imageAcquisitionDate : date,	
	imageAnalysisDate: date,
	imageAnalysisTimestamp: timestamp
}
+ ImageAnalysisProcessing
`ImageAnalysisProcessing{
	configuration {
		provider: "phenowaredb",
		imageAnalysisProcessingid: int
		imageAnalysisProcessingname: string
	}
	validatedProcess: bool,
	deletedProcess: bool,
	description: string,
	processingScript: binaire
}`
+ Image

+ CameraProfile

+ StationProfile

+ Watering

+ Weighing

+ PlantObservation