# Sass HTML Project

This project demonstrates how to use Sass for styling a simple HTML webpage. It includes a main HTML file and Sass stylesheets that enhance the design and maintainability of the styles.

## Project Structure

```
sass-html-project
├── src
│   ├── index.html          # Main HTML file for the project
│   └── styles
│       ├── main.scss      # Main Sass stylesheet
│       └── _variables.scss # Sass variables for consistent styling
├── package.json            # npm configuration file
└── README.md               # Project documentation
```

## Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd sass-html-project
   ```

2. **Install dependencies**:
   Make sure you have Node.js installed. Then run:
   ```bash
   npm install
   ```

3. **Compile Sass**:
   To compile the Sass files into CSS, run:
   ```bash
   npm run build
   ```

4. **Open the project**:
   Open `src/index.html` in your web browser to view the project.

## Usage Guidelines

- Modify the `_variables.scss` file to change colors, fonts, and other design elements globally.
- Add additional styles in `main.scss` as needed to customize the appearance of your webpage.
- Use the `npm run build` command whenever you make changes to the Sass files to ensure the CSS is up to date.