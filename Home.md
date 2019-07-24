pi@raspberrypi:~/blue_program/Himawari $ python3 0723_raspi_utf8_hensyuu.py 1
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: compiletime version 3.4 of module 'tensorflow.python.framework.fast_tensor_util' does not match runtime version 3.5
  return f(*args, **kwds)
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: builtins.type size changed, may indicate binary incompatibility. Expected 432, got 412
  return f(*args, **kwds)
Using TensorFlow backend.
2.2.4
1.14.0
ras : Connect......
ras : Successful Connected!!!
Initialize complete!
Selected ai mode
Segmentation fault
pi@raspberrypi:~/blue_program/Himawari $ python3 0724_himawari.py 1
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: compiletime version 3.4 of module 'tensorflow.python.framework.fast_tensor_util' does not match runtime version 3.5
  return f(*args, **kwds)
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: builtins.type size changed, may indicate binary incompatibility. Expected 432, got 412
  return f(*args, **kwds)
Using TensorFlow backend.
ras : Connect......
ras : Successful Connected!!!
Initialize complete!
Selected ai mode
load model.Segmentation fault
pi@raspberrypi:~/blue_program/Himawari $ python3 0724_himawari.py 1
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: compiletime version 3.4 of module 'tensorflow.python.framework.fast_tensor_util' does not match runtime version 3.5
  return f(*args, **kwds)
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: builtins.type size changed, may indicate binary incompatibility. Expected 432, got 412
  return f(*args, **kwds)
Using TensorFlow backend.
ras : Connect......
ras : Successful Connected!!!
Initialize complete!
Selected ai mode
load model.Segmentation fault
pi@raspberrypi:~/blue_program/Himawari $ python3 0724_himawari.py 1
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: compiletime version 3.4 of module 'tensorflow.python.framework.fast_tensor_util' does not match runtime version 3.5
  return f(*args, **kwds)
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: builtins.type size changed, may indicate binary incompatibility. Expected 432, got 412
  return f(*args, **kwds)
Using TensorFlow backend.
ras : Connect......
ras : Successful Connected!!!
Initialize complete!
Selected ai mode
load model.Traceback (most recent call last):
  File "0724_himawari.py", line 531, in <module>
    mclass.start()
  File "0724_himawari.py", line 71, in start
    self.ai_sano_Mode()
  File "0724_himawari.py", line 150, in ai_sano_Mode
    self.model = load_model(MODEL_FILE_NAME)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/saving/save.py", line 146, in load_model
    return hdf5_format.load_model_from_hdf5(filepath, custom_objects, compile)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/saving/hdf5_format.py", line 212, in load_model_from_hdf5
    custom_objects=custom_objects)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/saving/model_config.py", line 55, in model_from_config
    return deserialize(config, custom_objects=custom_objects)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/layers/serialization.py", line 89, in deserialize
    printable_module_name='layer')
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/utils/generic_utils.py", line 192, in deserialize_keras_object
    list(custom_objects.items())))
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/engine/network.py", line 1131, in from_config
    process_node(layer, node_data)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/engine/network.py", line 1087, in process_node
    layer(flat_input_tensors[0], **kwargs)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/engine/base_layer.py", line 634, in __call__
    outputs = call_fn(inputs, *args, **kwargs)
  File "/usr/local/lib/python3.5/dist-packages/tensorflow/python/keras/layers/core.py", line 785, in call
    return self.function(inputs, **arguments)
  File "C:\work\HIMAWARI\Himawari\Himawari\Himawari_R2D2.py", line 404, in <lambda>
TypeError: bad argument type for built-in operation
pi@raspberrypi:~/blue_program/Himawari $ 
