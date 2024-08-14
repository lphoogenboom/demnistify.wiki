*(Source: [Deep Convolutional Neural Networks as Generic Feature Extractors](https://ieeexplore.ieee.org/abstract/document/7280683))*

| No.	| Layer 			| Dimensions	| 	        |       	| Kernel	| Stride	| Padding	|
|---	|---				|			---:|  :---:	| :---		| :---:		|   :---:	|  :---:	|
|		|					| **Width** 	|**Height**	| **Depth**	| 			|			|			|
| 0  	| Input         	| 227      		| 227		|    3  	| -			| -			| -			|
| 1  	| Convolution   	| 55      		|  55		|   96  	| 11		| 4			| -			|
| 2  	| RELU      		| 55      		|  55		|   96  	| -			| -			| -			|
| 3  	| Pooling      		| 27      		|  27		|   96  	| 3			| 2			| -			|
| 4  	| Normalisation 	| 27      		|  27		|   96  	| -			| -			| -			|
| 5  	| Convolution   	| 27      		|  27		|  256  	| 5			| 1			| 2			|
| 6  	| RELU      		| 27      		|  27		|  256  	| -			| -			| -			|
| 7  	| Pooling      		| 13      		|  13		|  256  	| 3			| 2			| -			|
| 8  	| Normalisation 	| 13      		|  13		|  256  	| -			| -			| -			|
| 9  	| Covolution		| 13			|  13		|  384		| 3			| 1			| 1			|
| 10	| RELU				| 13			|  13		|  384		| -			| -			| -			|
| 11	| Convolution		| 13			|  13		|  384		| 3			| 1			| 1			|
| 12	| Relu				| 13			|  13		|  384		| -			| -			| -			|
| 13	| Convolution		| 13			|  13		|  256		| 3			| 1			| 1			|
| 14	| RELU				| 13			|  13		|  256  	| - 		| - 		| - 		|
| 15	| Pooling			|  6			|   6 		|  256  	| 3 		| 2 		| -			|
| 16	| Fully Connected	|  1			|   1		| 4096  	| - 		| - 		| -			|
| 17	| RELU				|  1			|   1		| 4096  	| - 		| - 		| -			|
| 18	| Dropout			|  1			|   1		| 4096  	| - 		| -			| -			|
| 19	| Fully Connected	|  1			|   1		| 4096  	| - 		| - 		| -			|
| 20	| RELU				|  1			|   1		| 4096  	| - 		| - 		| -			|
| 21	| Dropout			|  1			|   1		| 4096 		| - 		| - 		| -			|
| 22	| Fully Connected	|  1			|   1		| 1000 		| - 		| -			| -			|
| 23	| Soft Max			|  1			|   1		| 1000 		| - 		| -			| -			|

