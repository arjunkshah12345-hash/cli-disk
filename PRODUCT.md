# Space Scout
## Find wasted space

### Overview
Space Scout is a simple Command-Line Interface (CLI) tool designed to help users identify and manage disk space usage on their computers. By running Space Scout in the root directory, users can quickly discover what files and directories are taking up the most space and receive recommendations on what to delete.

### Target user
Space Scout is intended for users who want to free up disk space on their computers without needing to navigate complex file systems or use specialized tools. It's perfect for individuals who want a straightforward, easy-to-use solution for managing disk usage.

### Core features
* Scan the entire file system to identify large files and directories
* Provide interactive navigation to explore and delete files
* Offer basic recommendations for deletion, highlighting large files and directories

### Quick start
1. Install `ncdu` using `sudo apt install ncdu`
2. Run the Space Scout script with `sudo` privileges, targeting the root directory (e.g., `sudo ncdu -x /`)
3. Follow the interactive prompts to navigate and delete files

### Roadmap
* Implement ASCII animations and a banner to enhance the user experience
* Develop advanced recommendations for deletion, considering factors like file type and access timestamps
* Integrate a more intuitive and user-friendly interface, making it easier for users to manage disk space and delete files