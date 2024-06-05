
# Content of Each File in the Repository

## Overview

Our repository, `shoe_size_converter`, comprises several essential files organized in a clear structure to facilitate understanding and ease of use. Here, we provide an in-depth explanation of the content and purpose of each file in the repository.

## `README.md`

The `README.md` file is the cornerstone of any repository. It provides a comprehensive overview of the project, including its purpose, usage instructions, and project structure. It also contains a summary of the data quality and sources, emphasizing the reliability of our shoe size conversion data.

## `index.php`

The `index.php` file is the main PHP script that drives the shoe size conversion functionality. Below is a detailed breakdown of its content:

- **Data Path Definition**: 
  ```php
  $csvFile = 'data/shoe_sizes.csv';
  ```
  This line defines the path to the CSV file containing the shoe size data.

- **Internationalization Strings**:
  ```php
  $messages = [
      'no_match' => 'No matching shoe size found for EU size: ',
      'provide_eu_size' => 'Please provide an EU shoe size using the 'eu_size' query parameter.'
  ];
  ```
  These arrays store error messages, making it easy to localize and customize the script.

- **CSV Reading Function**:
  ```php
  function readCsv($filename) {
      // Function logic
  }
  ```
  This function reads the CSV file and returns the data as an associative array.

- **Size Conversion Functions**:
  ```php
  function findShoeSize($euSize, $sizes) {
      // Function logic
  }

  function cmToInch($cm) {
      return $cm / 2.54;
  }
  ```
  These functions find the corresponding shoe sizes and convert centimeters to inches.

- **Main Script Logic**:
  ```php
  $shoeSizes = readCsv($csvFile);
  $euSize = isset($_GET['eu_size']) ? $_GET['eu_size'] : null;

  if ($euSize !== null) {
      $result = findShoeSize($euSize, $shoeSizes);
      
      if ($result) {
          // Output the sizes
      } else {
          echo $messages['no_match'] . $euSize;
      }
  } else {
      echo $messages['provide_eu_size'];
  }
  ```
  This section reads the user input, processes the conversion, and handles errors.

## `data/shoe_sizes.csv`

The `shoe_sizes.csv` file stores the shoe size data in a structured format. It includes the following columns:
- **EU**: European shoe sizes.
- **US**: US shoe sizes.
- **UK**: UK shoe sizes.
- **CM**: Foot length in centimeters.

The data in this file is crucial for the conversion process. It provides a reference for the PHP script to map sizes between different systems accurately.

## `data/` Directory

The `data/` directory is where the `shoe_sizes.csv` file is stored. Keeping this file in a dedicated directory helps maintain a clean and organized repository structure.
