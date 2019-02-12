Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>

import numpy as np
import os
from PIL import Image
from tensorflow.python.keras.preprocessing import image
from tensorflow.python.keras.utils import to_categorical
import csv
import random


def preprocessing_image(file_path, width, height, channel):
    img = Image.open(file_path)

    if (channel == 1):
        img = img.convert('L')
    else:
        img = img.convert('RGB')

    img = img.resize((width, height), Image.BICUBIC)
    return image.img_to_array(img)

def create_label_dic(target_dir):
    dic = {}
    files = os.listdir(target_dir)

    for file in files:
        if file == ".DS_Store":
            continue

        label = int(file.split("_")[0])

        if label not in dic:
            dic[label] = file.split("_")[1]

    return dic

def write_label_file(label_path, dic):
    # 既存のラベルファイルを削除する
    if os.path.exists(label_path):
        os.remove(label_path)

    f = open(label_path, 'w')
    for key, value in dic.items():
        label_text = str(key) + "," + value + "\n"
        f.write(label_text)
    f.close()

def create_label_info(target_dir, label_path):
    if label_path is None:
        return
    
    dic = create_label_dic(target_dir)
    write_label_file(label_path, dic)

    return len(dic)

def cleansing_datas(X_np_array, T_np_array, category_num, is_to_categorical):
    X_np_array /= 255
    if is_to_categorical == True:
        T_np_array = to_categorical(T_np_array, category_num)
    return X_np_array, T_np_array

def load_images(target_dir, width, height, channel):
    files = os.listdir(target_dir)
    file_num = len(files)

    X_np_array = np.zeros((file_num, height, width, channel))
    T_np_array = np.zeros((file_num))

    for index in range(0, file_num):
        file = files[index]
        if file == ".DS_Store":
            continue
            
        file_path = target_dir + "/" + file   
        img_array = preprocessing_image(file_path, width, height, channel)
            
        # 教師ラベルは、ファイル名の先頭
        label =int(file.split("_")[0])

        X_np_array[index] = np.reshape(img_array, (1, height, width, channel))
        T_np_array[index] = label

        if index % 100 == 0:
            print( str(index) + "/"+ str(file_num) + " files loaded")

    return X_np_array, T_np_array

#---ファイル名のルール------
# 『ID_名前_xxx.拡張子』
#
#  ID   :教師ラベル
#  名前 :アプリで表示するため
#
#  /target_dir
#    |
#    |-train
#    |  |-000_りんご_1.png
#    |  |-000_りんご_2.png
#    |  |-000_りんご_3.png
#    |  |-001_みかん_1.png
#    |  |-001_みかん_2.png
#    |  |-001_みかん_3.png
#    |
#    |-test
#    |  |-000_りんご_4.png
#    |  |-001_みかん_4.png
#
def load_data_and_label(target_dir, width, height, channel, label_path):
    print("load_data start")
    
    category_num = create_label_info(target_dir, label_path)
    X_np_array, T_np_array = load_images(target_dir, width, height, channel)
    X_np_array, T_np_array = cleansing_datas(X_np_array, T_np_array, category_num)
    
    print("load_data end")
    return X_np_array, T_np_array, category_num

def load_data(target_dir, width, height, channel, category_num):
    X_np_array, T_np_array = load_images(target_dir, width, height, channel)
    X_np_array, T_np_array = cleansing_datas(X_np_array, T_np_array, category_num)
    return X_np_array, T_np_array

def delete_last(np_array, frame_num):
    for step in range(0, frame_num):
        last_element = np_array.shape[2]
        np_array = np.delete(np_array, [last_element - 3, last_element - 2, last_element - 1], axis = 2)
    return np_array

def delete_first(np_array, sequence_length, channel):
    while(sequence_length < (np_array.shape[2] / channel)):
        np_array = np.delete(np_array, [0, 1, 2], axis = 2)

    if(sequence_length == (np_array.shape[2] / channel)):
        return np_array
    else:
        return None

def load_sequence_images(target_dir, width, height, channel, sequence_length):
    files = os.listdir(target_dir)
    files.sort()
    file_num = len(files)

    current_scenario = -1
    frame_num = 0
    np_index = 0
    progress = 0

    X_np_array = np.zeros((file_num, height, width, channel * sequence_length))
    F_np_array = np.zeros((file_num))
    T_np_array = np.zeros((file_num))

    sequence_np_array = np.ndarray(shape = (height, width, channel * 0))

    for file in files:
        if file == ".DS_Store":
            continue
                
        fields = file.split("_")
        
        scenario = int(fields[2])
        if current_scenario != scenario:
            sequence_np_array = np.ndarray(shape = (height, width, channel * 0))
            current_scenario = scenario
            frame_num = 0

        file_path = target_dir + "/" + file   
        img_array = preprocessing_image(file_path, width, height, channel)

        sequence_np_array = np.c_[sequence_np_array, img_array]

        if sequence_length == (sequence_np_array.shape[2] / channel):
            X_np_array[np_index] = sequence_np_array
            sequence_np_array = np.delete(sequence_np_array, [0, 1, 2], axis = 2)

            label =int(fields[0])
            T_np_array[np_index] = label

            F_np_array[np_index] = frame_num

            np_index += 1

        frame_num += 1
        progress += 1
        if progress % 100 == 0:
            print( str(progress) + "/"+ str(file_num) + " files loaded")


    X_np_array = np.resize(X_np_array, (np_index, height, width, channel * sequence_length))
    F_np_array = np.resize(F_np_array, (np_index,))
    T_np_array = np.resize(T_np_array, (np_index,))

    return X_np_array, T_np_array, F_np_array

def load_sequence_data_and_label(target_dir, width, height, channel, sequence_length, label_path, is_categorical = True):
    print("load_data start")

    if is_categorical == True:
        category_num = create_label_info(target_dir, label_path)
    else:
        category_num = 1

    X_np_array, T_np_array, F_np_array = load_sequence_images(target_dir, width, height, channel, sequence_length)
    X_np_array, T_np_array = cleansing_datas(X_np_array, T_np_array, category_num, is_categorical)
    
    print("load_data end")
    return X_np_array, T_np_array, F_np_array, category_num

def load_sequence_data(target_dir, width, height, channel, sequence_length, category_num, is_categorical = True):
    X_np_array, T_np_array, F_np_array = load_sequence_images(target_dir, width, height, channel, sequence_length)
    X_np_array, T_np_array = cleansing_datas(X_np_array, T_np_array, category_num, is_categorical)
    return X_np_array, T_np_array, F_np_array











import numpy as np
from tensorflow.python.keras.applications.vgg16 import VGG16
from tensorflow.python.keras.applications.inception_v3 import InceptionV3
from tensorflow.python.keras.models import Sequential, model_from_json, Model
from tensorflow.python.keras.layers import Dense, Activation, Dropout, Input, concatenate
from tensorflow.python.keras.layers import Conv2D, MaxPooling2D, Flatten, GlobalAveragePooling2D
from tensorflow.python.keras.initializers import TruncatedNormal
from tensorflow.python.keras.utils import to_categorical
from tensorflow.python.keras.callbacks import EarlyStopping , ModelCheckpoint
from tensorflow.python.keras.datasets import mnist
from tensorflow.python.keras.preprocessing import image
from tensorflow.python.keras.preprocessing.image import ImageDataGenerator
from tensorflow.python.training.momentum import MomentumOptimizer
from tensorflow.python.training.adam import AdamOptimizer
from PIL import Image

from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
import sys
import os
import csv

import cv2
from datetime import datetime
import DataLoader

class IMAGE_MODEL:
    def __init__(self):
        self.pred_np_array = np.zeros((1, 128, 128, CHANNEL_NUM * SEQUENCE_LENGTH))
        return super().__init__()

    def create_model(self, category_num, sequence_length):
        in_conv = Input((SIZE_Y, SIZE_X, CHANNEL_NUM * sequence_length), name = "in_conv")

        conv = Conv2D(
            32,
            kernel_size = (2, 2),
            padding='same',
            activation='relu')(in_conv)

        pooling = MaxPooling2D(2)(conv)

        conv = Conv2D(
            16,
            (2, 2),
            padding='same',
            activation='relu')(pooling)

        pooling = MaxPooling2D(2)(conv)

        conv = Conv2D(
            8,
            (2, 2),
            strides = 1,
            padding='same',
            activation='relu')(pooling)

        pooling = MaxPooling2D(2)(conv)

        in_dense = Flatten()(pooling)

        in_feature = Input(shape = (1,), name = "in_feature")
        
        in_dense = concatenate([in_dense, in_feature])

        hidden_nodes = [512]

        for hidden_node in hidden_nodes:
            dense = Dense(
                        hidden_node,
                        activation = 'relu',
                        kernel_initializer = TruncatedNormal(stddev = 0.01))(in_dense)

            in_dense = Dropout(0.5)(dense)

        out = Dense(
                category_num,
                activation = 'softmax',
                kernel_initializer = TruncatedNormal(stddev = 0.01))(in_dense)

        self.model = Model(inputs = [in_conv, in_feature], outputs = out)

        self.compile_model()

    def compile_model(self):
        self.model.compile(
            loss = 'categorical_crossentropy',
            optimizer = AdamOptimizer(),
            metrics=['accuracy'])

    def plotACC(self, hist):
        plt.plot(
            hist.history['acc'],
            "o-",
            label = 'accuracy')

        plt.plot(
            hist.history['val_acc'],
            "o-",
            label = 'val_acc')

        plt.title('model accuracy')
        plt.xlabel('epochs')
        plt.ylabel('accuracy')
        plt.legend(loc = 'lower right')
        plt.show()

    def plotLoss(self, hist):
        plt.plot(
            hist.history['loss'],
            "o-",
            label = 'loss')

        plt.plot(
            hist.history['val_loss'],
            "o-",
            label = 'val_loss')

        plt.title('model loss')
        plt.xlabel('epochs')
        plt.ylabel('loss')
        plt.legend()
        plt.show()

    def plotHistory(self, hist):
        self.plotACC(hist)
        self.plotLoss(hist)

    def saveModel(self):
        json_string = self.model.to_json()
        json_file = open(MODEL_FILE_NAME, 'w')
        json_file.write(json_string)

    def loadModel(self):
        with open(MODEL_FILE_NAME) as json_file:
            json_string = json_file.read()
            self.model = model_from_json(json_string)
        
        self.compile_model()
        self.model.load_weights(WEIGHTS_FILE_NAME)

    def learn(self, X_train, T_train, F_train):
        early_stopping = EarlyStopping(monitor = 'val_loss', patience = 10, verbose = 1)
        model_checpoint = ModelCheckpoint(
                            filepath = WEIGHTS_FILE_NAME,
                            monitor = 'val_loss',
                            verbose = 0,
                            save_best_only = True,
                            save_weights_only = True,
                            mode = 'auto')
        
        minibatch_size = 30
        hist = self.model.fit(
                [X_train, F_train],
                T_train,
                epochs = 100,
                batch_size = minibatch_size,
                validation_split = 0.1,
                callbacks = [early_stopping, model_checpoint])

        self.plotHistory(hist)

    def evaluate(self, X_test, T_test):
        loss_and_metrics = self.model.evaluate(X_test, T_test)
        print(loss_and_metrics)

        with open(DIRECTORY_NAME + "result.csv", "a") as f:
            timestamp = datetime.now().strftime("%Y/%m/%d %H:%M:%S")
            acc = str(loss_and_metrics[1])
            f.write(timestamp + ","+ acc + "\n")

    def evaluate_class(self, X_test, T_test, F_test):
        top = 3

        with open(DIRECTORY_NAME + "pred.csv", "w") as f:
            f.write("テスト番号,フレーム番号,正解,")
            for cand_index in range(top):
                f.write("予測{0}, 確率{0},".format(cand_index + 1))
        
            f.write("\n")

        for test_index in range(len(T_test)):
            test_data = X_test[test_index]
            test_data = np.reshape(test_data, (1, test_data.shape[0], test_data.shape[1], test_data.shape[2]))

            f_data = F_test[test_index]
            f_data = np.reshape(f_data, (1, 1))

            preds = self.model.predict([test_data, f_data])
            results = self.decode_predictions(preds, top = top)

            with open(DIRECTORY_NAME + "pred.csv", "a") as f:
                f.write("{0},{1},{2},".format(test_index, F_test[test_index], T_test[test_index]))

                for result in results:
                    f.write("{0},{1},".format(result[1], result[2]))

                f.write("\n")

    def evaluate_linear(self, X_test, T_test):
        with open(DIRECTORY_NAME + "pred.csv", "w") as f:
            f.write("テスト番号, 予測結果, 正解\n")
        
        for test_index in range(len(T_test)):
            test_data = X_test[test_index]
            test_data = np.reshape(test_data, (1, test_data.shape[0], test_data.shape[1], test_data.shape[2]))
            preds = self.model.predict(test_data)

            with open(DIRECTORY_NAME + "pred.csv", "a") as f:
                f.write(str(test_index) + "," + str(preds[0][0]) + "," + str(T_test[test_index]) + "\n")

    def preprocessing_image(self, file_path, width, height, channel):
        img = Image.open(file_path)

        if (channel == 1):
            img = img.convert('L')
        else:
            img = img.convert('RGB')

        img = img.resize((width, height), Image.BICUBIC)
        return image.img_to_array(img)

    def predict(self, img_path):
        self.pred_np_array = np.delete(self.pred_np_array, [0, 1, 2], axis = 3)
        img = DataLoader.preprocessing_image(img_path, SIZE_X, SIZE_Y, CHANNEL_NUM)
        img = np.expand_dims(img, axis = 0)
        img /= 255

        self.pred_np_array = np.c_[self.pred_np_array, img]
        preds = self.model.predict(self.pred_np_array)

        return self.decode_predictions(preds[0], top = 1)

    def decode_predictions(self, pred, top = 1):
        results = []
        key = 0

        for prob in pred[0]:
            results.append(('dummy', str(key), prob))
            key = key + 1

        results = sorted(results, key = lambda x: -x[COLUMN_PROBABILITY])
        del results[top:]
        return results
    
    def show_results(self, results):

        dic = {}
        with open(LABEL_NAME_CSV, 'r') as f:
            reader = csv.reader(f)
            for row in reader:
                dic[row[0]] = row[1]

        for result in results:
            probalitity = round(result[COLUMN_PROBABILITY], 2)
            print(dic[result[COLUMN_CATEGORY]] + ',' + str(probalitity))

def unison_shuffled_copies3(a, b, c):
    p = np.random.permutation(len(a))
    return a[p], b[p], c[p]

DIRECTORY_NAME = os.path.dirname(os.path.abspath(__file__)) + '\\'
MODEL_FILE_NAME = DIRECTORY_NAME + 'model.json'
WEIGHTS_FILE_NAME = DIRECTORY_NAME + 'weights.hdf5'
LEARNING_IMAGE_DIR =  DIRECTORY_NAME + 'images'
LEARNING_IMAGE_TEST_DIR = LEARNING_IMAGE_DIR + "\\" + "test"
LEARNING_IMAGE_TRAIN_DIR = LEARNING_IMAGE_DIR + "\\" + "train"
LABEL_NAME_CSV = DIRECTORY_NAME + 'label_name.csv'

#結果
COLUMN_CATEGORY = 1
COLUMN_PROBABILITY = 2

# モデル定義
SIZE_X = 128
SIZE_Y = 128
CHANNEL_NUM = 3
SEQUENCE_LENGTH = 5

image_model = IMAGE_MODEL()

option = len(sys.argv)
if (1 < option):
    if (sys.argv[1] == 'learning'):
        #学習
        X_train, T_train, F_train, category_num = DataLoader.load_sequence_data_and_label(
                                            LEARNING_IMAGE_TRAIN_DIR,
                                            SIZE_X,
                                            SIZE_Y,
                                            CHANNEL_NUM,
                                            SEQUENCE_LENGTH,
                                            LABEL_NAME_CSV,
                                            True)

        X_train, T_train, F_train = unison_shuffled_copies3(X_train, T_train, F_train)

        image_model.create_model(category_num, SEQUENCE_LENGTH)
        image_model.learn(X_train, T_train, F_train)
        image_model.saveModel()

    image_model.loadModel()
    category_num = image_model.model.output_shape[1]
    X_test, T_test, F_test = DataLoader.load_sequence_data(
                                LEARNING_IMAGE_TEST_DIR,
                                SIZE_X,
                                SIZE_Y,
                                CHANNEL_NUM,
                                SEQUENCE_LENGTH,
                                category_num,
                                False)

    if 1 < category_num:
        image_model.evaluate_class(X_test, T_test, F_test)
    else:
        image_model.evaluate_linear(X_test, T_test)

else:
    #識別
    image_model.loadModel()
    image_model.predict()
    print('start')

    while(True):
        img_path = input()
        results = image_model.predict(img_path)
        image_model.show_results(results)
