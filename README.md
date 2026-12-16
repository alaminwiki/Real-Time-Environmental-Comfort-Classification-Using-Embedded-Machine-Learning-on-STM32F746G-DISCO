# Real-Time Indoor Environmental Comfort Classification Using Embedded Machine Learning with an RBF-SVM on STM32

## Project Picture 
<img width="3893" height="2389" alt="Disco_Board_Project_Demostration_Pic_1" src="https://github.com/user-attachments/assets/665f0a1f-119c-4576-a537-7146b8d23002" />

<img width="1712" height="995" alt="Disco_Board_Project_Demostration_Pic_2" src="https://github.com/user-attachments/assets/3063951a-4ad2-425b-b6ca-d0e5671dcd16" />



## Project Overview

This project presents an embedded machine learning system for real-time indoor environmental comfort classification using an STM32 microcontroller. It uses a **Radial Basis Function Support Vector Machine (RBF-SVM)** to classify indoor environmental conditions based on temperature and light intensity measurements.

The system collects environmental data through an **LM35 temperature sensor** and a **Light Dependent Resistor (LDR)**. These sensor readings are processed by the STM32 microcontroller, which performs real-time classification using a pre-trained RBF-SVM model deployed directly on the embedded platform.

The classification results are displayed on an LCD, providing immediate feedback about the detected indoor environmental condition.

## Key Features

- **Embedded Machine Learning:** Runs a trained machine learning model directly on an STM32 microcontroller.
- **RBF-SVM Classification:** Uses a Support Vector Machine with a Radial Basis Function kernel.
- **Real-Time Monitoring:** Continuously measures indoor temperature and light intensity.
- **Environmental Sensing:** Uses an LM35 temperature sensor and an LDR.
- **On-Device Inference:** Performs SVM prediction without requiring cloud connectivity or an external computer.
- **LCD Visualization:** Displays sensor measurements and classification results.
- **Low-Resource Implementation:** Uses a compact model with 23 support vectors for embedded deployment.

## Hardware Components

| Component | Purpose |
|---|---|
| STM32F746G-Discovery | Main embedded processing platform |
| LM35 | Temperature measurement |
| LDR | Light intensity measurement |
| LCD Display | Displays sensor readings and classification results |

## Machine Learning Methodology

The project uses a trained RBF-SVM classifier developed using Python and deployed in C on the STM32 platform.

The implementation involves:

1. Collecting and preparing temperature and light sensor data.
2. Training an RBF-SVM classification model.
3. Applying feature scaling using StandardScaler.
4. Extracting the support vectors, dual coefficients, and intercept from the trained model.
5. Converting the trained model parameters into a C header file.
6. Implementing the RBF kernel and SVM decision function in embedded C.
7. Performing real-time inference using sensor measurements.

The deployed model contains 23 support vectors, allowing the STM32 to execute classification locally.

## Technologies Used

- **Programming Languages:** C, Python
- **Machine Learning:** Support Vector Machine (SVM), RBF Kernel
- **Libraries:** Scikit-learn, NumPy
- **Embedded Development:** STM32CubeIDE, STM32 HAL
- **Hardware:** STM32F746G-Discovery, LM35, LDR

## System Workflow

1. The LM35 measures the indoor temperature.
2. The LDR measures the ambient light level.
3. The STM32 reads the sensor signals through its ADC.
4. Sensor values are normalized using the training-time scaling parameters.
5. The embedded RBF-SVM calculates the decision function.
6. The system determines the environmental comfort class.
7. The classification result and sensor readings are displayed on the LCD.

## Project Objectives

- Explore the practical implementation of embedded machine learning.
- Deploy an RBF-SVM classifier on a resource-constrained microcontroller.
- Perform real-time environmental classification without cloud processing.
- Demonstrate the integration of machine learning, sensor interfacing, and embedded systems.

## Future Improvements

- Integrate additional environmental sensors, such as humidity and air-quality sensors.
- Optimize memory usage and inference execution time.
- Evaluate classification accuracy using real-world environmental data.
- Develop wireless monitoring and data-logging capabilities.
- Explore other lightweight machine learning algorithms for comparison.

## Applications

Potential applications include:

- Smart room monitoring systems.
- Intelligent indoor environmental monitoring.
- Smart building automation.
- Embedded AI and TinyML research.
- IoT-based environmental monitoring systems.


## Conclusion

This project demonstrates the deployment of an RBF-SVM-based embedded machine learning model on an STM32 microcontroller for real-time indoor environmental comfort classification. By combining environmental sensors, machine learning, and embedded hardware, it explores a practical approach to implementing intelligent environmental monitoring directly on resource-constrained devices.
