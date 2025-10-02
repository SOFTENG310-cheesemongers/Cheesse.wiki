### Note
You can also refer to ReadME.md on setting the project! 

## Docker

If you have docker installed (see <https://docs.docker.com/get-started/get-docker/> for installation instructions), you can use the docker container built from this repository to streamline installation.

### Prerequisites

For this you just need a up-to-date version of docker

### Installation

Start by cloning the repository (`git clone https://github.com/SOFTENG310-cheesemongers/Cheesse`), then `cd` into the directory (`cd Cheesse`), then you can run the container by running `docker compose up`. 

## Native

### Prerequisites  
Make sure you have the following installed on your system:  
- **Node.js** (v16 or later)  
- **npm** (comes with Node.js)
- If you don't have: node.js go [here](https://nodejs.org/en/download) to get it.

### Installation  
Make sure to run the below code after forking and cloning the repository

```bash
cd frontend
npm install
```

### Running the Project
Start the development server:
```bash
npm start
```
A link should open automatically on your browser. 
If it doesn't go to: [here](http://localhost:3000/)

### Testing
Run automated tests with:
```bash
npm test
```