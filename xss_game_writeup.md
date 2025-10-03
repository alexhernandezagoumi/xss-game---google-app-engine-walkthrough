# XSS Game - Writeup

This repository contains a complete walkthrough of the **Google XSS Challenge**  
([XSS Game](https://xss-game.appspot.com/)) with improved explanations, working payloads, and step-by-step solutions.

Author: Alex Hernández Agoumi  

---

## Table of Contents
1. [Level 1](#level-1)
2. [Level 2](#level-2)
3. [Level 3](#level-3)
4. [Level 4](#level-4)
5. [Level 5](#level-5)
6. [Level 6](#level-6)
7. [Conclusion](#conclusion)

---

## Level 1

**Challenge:** Inject a payload directly in the URL to trigger an alert.  

**Solution:**  
```html
<script>alert('XSS')</script>
```  

Placing this directly in the query string executes successfully, because the application reflects input without sanitization.  

✅ Vulnerability confirmed.

---

## Level 2

**Challenge:** The basic `<script>` tag is blocked. We need to try alternative tags.  

**Solution:**  
```html
<img src=x onerror=alert('XSS')>
```  

The `<img>` tag is widely used for bypassing restrictions. By using the `onerror` event handler, we can still trigger arbitrary JavaScript execution.

✅ Challenge solved.

---

## Level 3

**Challenge:** Input is reflected inside an HTML context that attempts to display an image.  

**Solution:**  
```html
<img src=x onerror="alert('Image Error')">
```  

Explanation: Even if the image source does not exist, the `onerror` attribute executes.  
This allows us to run arbitrary JavaScript code.  

✅ Challenge solved.

---

## Level 4

**Challenge:** A countdown timer is displayed, and the input field does not immediately execute JavaScript code.  

**Solution:**  
URL encoding can help bypass restrictions. The payload below breaks out of the JavaScript context:  

```html
");alert('XSS');// 
```  

This works because we prematurely close the existing JavaScript string, inject our payload, and comment out the rest.  

✅ Challenge solved.

---

## Level 5

**Challenge:** The parameter `next` inside the URL is vulnerable.  

**Solution:**  
We can inject JavaScript directly using the `javascript:` scheme.  

```html
javascript:alert('XSS')
```  

If executed in the browser, this triggers our payload.  
Be careful with quotation marks; double quotes work best here.  

✅ Challenge solved.

---

## Level 6

**Challenge:** The vulnerable code performs requests to user-controlled URLs.  

**Correct Solution:**  
We can abuse the `data:` URI scheme to execute JavaScript directly without needing an external server.  

```html
data:text/html,<script>alert('XSS')</script>
```  

This bypass works because the browser interprets the `data:` URI as inline HTML/JS, executing it immediately.  

✅ Final challenge solved!

---

## Conclusion

We successfully exploited all 6 levels of the **XSS Game** by Google.  
This write-up shows multiple techniques for exploiting XSS vulnerabilities, including:

- Basic `<script>` injection  
- Event handler abuse (`onerror`)  
- Breaking out of JavaScript strings  
- Using `javascript:` and `data:` URI schemes  

These are classic approaches to **Cross-Site Scripting** and highlight why proper sanitization and output encoding are critical in web applications.

---
