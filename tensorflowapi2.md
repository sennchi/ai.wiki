* tf  
  * gfile   
    * Exists(data_file)   
  * decode_csv(value, record_defaults=_CSV_COLUMN_DEFAULTS)    
  * equal(labels, '>50K')   
  * data    
    * TextLineDataset(data_file)   
      * shuffle(buffer_size=_SHUFFLE_BUFFER)   
  * contrib  
    * learn  
      * datasets   
        * base  
          * load_csv_with_header(filename=IRIS_TRAINING,target_dtype=np.int,features_dtype=np.float32)    
            * data   
            * target  
  * feature_column   
    * numeric_column("x", shape=[4])    
    * numeric_column('age')  
属于连续特征列。  
    * bucketized_column(age, boundaries=[18, 25, 30, 35, 40, 45, 50, 55, 60, 65])   
属于连续分组非线性特征列。  
    * categorical_column_with_vocabulary_list('relationship', ['Husband', 'Not-in-family', 'Wife', 'Own-child', 'Unmarried','Other-relative'])     
属于离散特征列。    
    * categorical_column_with_hash_bucket('occupation', hash_bucket_size=1000)   
属于离散特征列。    
    * crossed_column(['education', 'occupation'], hash_bucket_size=1000)   
组合列   
    * crossed_column([age_buckets, 'education', 'occupation'], hash_bucket_size=1000)   
嵌套组合列   
  * layers  
  * losses  
  * train   
    * FtrlOptimizer(learning_rate=0.1,l1_regularization_strength=1.0,l2_regularization_strength=1.0))    
  * estimator  
已经包含几个预制的评估器LinearClassifier、LinearRegressor、DNNClassifier、DNNRegressor、DNNLinearCombinedClassifier、DNNLinearCombinedRegressor。    
    * LinearClassifier(
    model_dir=model_dir, feature_columns=base_columns + crossed_columns,optimizer=tf.train.FtrlOptimizer(learning_rate=0.1,l1_regularization_strength=1.0,l2_regularization_strength=1.0))      
l1和l2参数解决过拟合的问题。   
      * train(input_fn=lambda: input_fn(train_data, num_epochs, True, batch_size))   
      * evaluate(input_fn=lambda: input_fn(test_data, 1, False, batch_size))  
    * LinearRegressor  
    * DNNClassifier  
    * DNNRegressor    
    * DNNLinearCombinedClassifier   
    * DNNLinearCombinedRegressor    
    * DNNClassifier(feature_columns=feature_columns,hidden_units=[10, 20, 10],n_classes=3,model_dir="/tmp/iris_model")   
利用这个类可以定制自己的评估器    
      * train(input_fn=train_input_fn, steps=2000)   
      * evaluate(input_fn=test_input_fn)["accuracy"]    
      * predict(input_fn=predict_input_fn)   
    * inputs    
      * numpy_input_fn(x={"x": np.array(training_set.data)},y=np.array(training_set.target),num_epochs=None,shuffle=True)   
把numpy arrays传给input函数。  
      * pandas_input_fn(x=pd.DataFrame({"x": x_data}),y=pd.Series(y_data),...)   
把pandas dataframes传给input函数。  
  * SparseTensor(indices=[[0,1], [2,4]],values=[6, 0.5],dense_shape=[3, 5])  


