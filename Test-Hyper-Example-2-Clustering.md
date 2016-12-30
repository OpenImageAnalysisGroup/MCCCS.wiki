2. Aufruf (Docker auf Mac):

root@44324df355e9:/start/example_data/hyper_example_2_clustering# bash process_hyper_example_2_clustering.sh 
Start clustering.
°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°
°                                                                   °
°                          Welcome to the                           °
°       'Multi Channel Classification and Clustering System'        °
°                                                                   °
°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°
°                                                                   °
°          V1.0 developed in January till April 2015                °
°          by the following members of the Research Group           °
°                                                                   °
°          - IMAGE ANALYSIS at IPK -                                °
°                                                                   °
°          Jean-Michel Pape and                                     °
°          Dr. Christian Klukas (Head of group)                     °
°                                                                   °
°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°
°                                                                   °
°              !! Script will stop in case of error. !!             °
°           !!  Last output is READY in case of no error !!         °
°                                                                   °
°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°°
mcccs jar: /start/mcccs.jar:/start/lib/iap.jar:/start/lib/bio.jar
CPUS: "4"
Parallel command: parallel --gnu -j 4
Java command: java -classpath /start/mcccs.jar:/start/lib/iap.jar:/start/lib/bio.jar workflow

Start clustering.

Use model to predict result for data:
1. Convert image to ARFF.
2. Apply clustering.
3. Create Fcluster image.
4. Quantify areas.
5. Transform result CSV file into column oriented CSV file.
.[dc].
..java.io.IOException: number expected, read Token[@relation], line 393158
	at weka.core.converters.ArffLoader$ArffReader.errorMessage(ArffLoader.java:250)
	at weka.core.converters.ArffLoader$ArffReader.getInstanceFull(ArffLoader.java:602)
	at weka.core.converters.ArffLoader$ArffReader.getInstance(ArffLoader.java:432)
	at weka.core.converters.ArffLoader$ArffReader.readInstance(ArffLoader.java:401)
	at weka.core.converters.ArffLoader$ArffReader.readInstance(ArffLoader.java:387)
	at weka.core.converters.ArffLoader.getNextInstance(ArffLoader.java:1093)
	at weka.core.converters.ConverterUtils$DataSource.hasMoreElements(ConverterUtils.java:372)
	at weka.filters.Filter.filterFile(Filter.java:1060)
	at weka.filters.Filter.runFilter(Filter.java:1321)
	at weka.filters.unsupervised.instance.Resample.main(Resample.java:509)
java.io.IOException: number expected, read Token[@relation], line 393158
	at weka.core.converters.ArffLoader$ArffReader.errorMessage(ArffLoader.java:250)
	at weka.core.converters.ArffLoader$ArffReader.getInstanceFull(ArffLoader.java:602)
	at weka.core.converters.ArffLoader$ArffReader.getInstance(ArffLoader.java:432)
	at weka.core.converters.ArffLoader$ArffReader.readInstance(ArffLoader.java:401)
	at weka.core.converters.ArffLoader$ArffReader.readInstance(ArffLoader.java:387)
	at weka.core.converters.ArffLoader.getNextInstance(ArffLoader.java:1093)
	at weka.core.converters.ConverterUtils$DataSource.hasMoreElements(ConverterUtils.java:372)
	at weka.clusterers.ClusterEvaluation.printClusterings(ClusterEvaluation.java:1070)
	at weka.clusterers.ClusterEvaluation.evaluateClusterer(ClusterEvaluation.java:763)
	at weka.clusterers.AbstractClusterer.runClusterer(AbstractClusterer.java:204)
	at weka.clusterers.EM.main(EM.java:1473)