# Flashing-Morse-Code

##  Description  

This project involves setting up an **ESP32 microcontroller** to host a web server that allows users to input text through a browser.  

When a message is entered:

1. The ESP32 receives the text input via the hosted webpage.
2. The text is converted into Morse code format.
3. The onboard or external LED flashes according to Morse code timing:
   - **Dot (·)** → Short blink  
   - **Dash (–)** → Long blink  
   - Short gap between symbols  
   - Medium gap between letters  
   - Long gap between words  

This project demonstrates wireless communication, web server implementation, and hardware control using ESP32.

---

##  Components Required  

- ESP32 Development Board  
- LED (or built-in LED)  
- Resistor (220Ω)  
- Jumper wires  
- Wi-Fi network  

---

##  Working Principle  

1. ESP32 connects to a Wi-Fi network.  
2. It hosts a local web server with an input field.  
3. User enters a message in the browser.  
4. ESP32 converts the message into Morse code using predefined mappings.  
5. LED blinks according to Morse timing rules.  

---

## Morse Code Timing Rules  

- Dot (·) → 1 unit ON  
- Dash (–) → 3 units ON  
- Gap between dots/dashes → 1 unit OFF  
- Gap between letters → 3 units OFF  
- Gap between words → 7 units OFF  

---

##  System Flow  

**User Input (Browser) → ESP32 Web Server → Text to Morse Conversion → LED Blinking**

---

## Expected Output  

- A web page hosted by ESP32 where user enters text.  
- LED flashes Morse code corresponding to entered message.  
- Real-time wireless control via browser.  
