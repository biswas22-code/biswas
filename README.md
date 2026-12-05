
# AI-Based Predictive Maintenance for Industrial Motors

Final project for the Building AI course.

## Summary

This project uses artificial intelligence and machine learning to identify abnormal operating conditions in industrial electric motors by analyzing temperature, vibration, and electrical current.

## Background

Electric motors are widely used in industrial automation and manufacturing. Unexpected motor failures can cause production delays, expensive repairs, and safety problems.

This project aims to address the following problems:

* Unexpected motor failures
* Expensive maintenance and repair costs
* Unplanned production downtime
* Inefficient maintenance schedules

My motivation comes from my interest in automation and electrical engineering.

## How is it used?

Sensors collect temperature, vibration, and electrical current measurements from industrial motors.

A machine learning model analyzes the measurements and classifies the motor condition as normal or abnormal. If abnormal behavior is detected, the system recommends an inspection.

The intended users are maintenance technicians, automation engineers, and manufacturing companies.

## Data sources and AI methods

The project uses simulated motor sensor data for demonstration purposes.

The input variables are:

* Motor temperature in degrees Celsius
* Vibration in mm/s
* Electrical current in amperes

The proposed AI method is supervised machine learning using a Random Forest classifier.

Python and the scikit-learn library can be used to train and evaluate the model.

## Challenges

The system cannot guarantee that every motor failure will be detected.

Potential challenges include:

* Limited availability of real industrial training data
* Incorrect predictions and false alarms
* Sensor measurement errors
* Data security and privacy
* Differences between motor types and operating conditions

Human supervision remains necessary. The AI system should not replace certified industrial safety systems.

## What next?

In the future, this project could be developed by:

* Collecting real industrial motor sensor data
* Connecting the system to PLC and SCADA systems
* Developing a real-time monitoring dashboard
* Sending automatic maintenance notifications
* Improving prediction accuracy using additional training data

## Acknowledgments

* Building AI course by the University of Helsinki and Reaktor
* Python and scikit-learn
* ChatGPT was used to assist with project planning, documentation, and machine learning code development.

The project is an educational demonstration and has not been validated on real industrial equipment.
