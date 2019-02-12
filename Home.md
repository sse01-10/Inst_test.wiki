Welcome to the Inst_test wiki!

main<br>
　InstrumentWorker<br>

sub<br>
　calc<br>
　home<br>
　instrument<br>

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
