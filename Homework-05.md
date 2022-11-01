# Homework 05: Research and answer the following questions
## Link to work
[Homework 05](https://docs.google.com/document/d/1AYYiagkp4t687HaQbtGFdzpgZLt4-6mKYnMB2NOAfuo/edit)
***
### Summary
I researched various topics such as keystrokes, bitmap, and video controllers 
***
## Work

### **Describe the process by which software recognizes keystrokes. (2 points)**
- When a key is pressed, a circuit in the board is closed and the microprocessor on it looks at the map in its ROM to compare the circuit location. For example, the keyboard signals the CPU where a keyboard controller monitors for keystrokes, then it is passed to the OS where a Key Press, Up, Or Down is recognized. Does the system then determine whether the key combination was a signal for the OS, (like CTRL+C) 

- Source: [Discussion](https://ideonexus.com/wp-content/uploads/2010/01/20090204discussion01.pdf)

### **What is a bitmap? How does a bitmap's chromatic resolution affect its size? (2 points)**
- Also known as a bit array or bitmap index, it's a mapping from some domain (like a range of integers) into bits. (binary digit) It’s a type of memory organization or image file format used to store and process digital images. Depending on how many digits there are can represent a different color. The more colors the larger the bitmap is due to all of the digits representing that color, making it harder to register. Getting rid of colors reduces the quality of the image. 

- Source:[ Bitmap - Wikipedia](https://en.wikipedia.org/wiki/Bitmap) , What does bitmap mean 

### **Why does a video controller have its own processor and memory? (2 points)**
- A video processor and memory (CPU and RAM) for reading, writing, and converting the contents of a video. It can change the video modes or change the video contents. The video compressor controls the character generator, color attribute RAM, palette registers, and sprite logic. 

- Source: [Video display controller (https://en.wikipedia.org/wiki/Video_display_controller#:~:text=Video%20coprocessors%20have%20their%20own,RAM%20to%20a%20video%20signal.)

### **Describe the process of automated speech recognition. What types of interpretation errors are inherent to this process? (2 points)**
- The voice from the user turns is created into a sound wave where any background noise is reduced as possible. The sound wave is then broken into parts called phonemes, making it easier for the device to read what the user said. It then uses the chains created by the parts to calculate a response. Words that sound similar, like whether or weather could cause issues for the ASR, along with strong accents.
 
- Source: [Automatic Speech Recognition](https://usabilitygeek.com/automatic-speech-recognition-asr-software-an-introduction/#:~:text=It%20involves%20human%20programmers%20going,expand%20its%20comprehension%20of%20speech.)