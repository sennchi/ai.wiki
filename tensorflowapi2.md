* tf  
  * contrib  
    * learn  
      * datasets   
        * base  
          * load_csv_with_header(filename=IRIS_TRAINING,target_dtype=np.int,features_dtype=np.float32)    
            * data   
            * target  
  * feature_column   
    * numeric_column("x", shape=[4])    
  * layers  
  * losses  
  * estimator  
已经包含几个预制的评估器LinearClassifier、LinearRegressor、DNNClassifier、DNNRegressor、DNNLinearCombinedClassifier、DNNLinearCombinedRegressor。    
    * LinearClassifier  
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







