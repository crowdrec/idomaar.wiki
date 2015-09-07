To use eval.py from CLI:
`spark-submit eval.py recommendationFile outputFile configuration.json`

* RecommendationFile: idomaar-format compliant file with a list of recommendation (check data format)
* outputFile: where to save the evaluation
* configuration.json: `[{conf1},{conf2},...]` where conf1 = 
 *  `{'mode':'precision@N', 'NList' = [1,2,5,...]}`
 *  `{'mode':'precision'}`
 *  `{'mode':'recall@N', 'NList' = [1,2,5,...]}`
 *  `{'mode':'recall'}`
