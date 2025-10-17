# Simple Captcha Solver App

This is a single-file, responsive web application designed to help users solve image-based captchas. It provides a user interface to load captcha images from a URL (or uses a default sample image) and allows the user to input the perceived text. For the included `sample.png`, it offers a basic validation check.

## Features

*   **Image Loading:** Load captcha images by providing their URL.
*   **Default Image:** Automatically loads `sample.png` if no URL is specified or as a default.
*   **URL Parameter Support:** Images can be loaded directly via the `?url=` query parameter (e.g., `index.html?url=https://example.com/captcha.png`).
*   **Responsive Design:** Built with Tailwind CSS for an optimal experience across various screen sizes.
*   **Basic Validation:** For the `sample.png`, a hardcoded solution check is included.

## Usage

1.  **Open `index.html`:** Simply open the `index.html` file in your web browser.
2.  **Load Default Captcha:** The `sample.png` image will be loaded by default.
3.  **Load Custom Captcha:**
    *   Enter an image URL into the "Image URL" input field.
    *   Click the "Load Image" button.
    *   Alternatively, you can append the `?url=` query parameter to your browser's address bar when opening `index.html`. For example:
        `file:///path/to/your/project/index.html?url=https://example.com/path/to/your/captcha.png`
4.  **Enter Solution:** Type the text you see in the captcha image into the "Enter Captcha Text" field.
5.  **Submit:** Click the "Submit Solution" button to check your input.

## Technologies Used

*   **HTML5:** For the basic structure of the web page.
*   **Tailwind CSS:** For styling and ensuring responsiveness.
*   **JavaScript (ES6+):** For interactive elements, URL parameter handling, and basic client-side logic.

## License

This project is licensed under the MIT License. See the `LICENSE` file for full details.
