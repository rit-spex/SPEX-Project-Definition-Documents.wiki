branch, clone, and other instructions fo creating a PDD from the template

# How to Write a Project Definition Document (PDD)

We use Github pull requests to manage the review process for PDDs and keep an up-to-date history of all proposed projects. This guide will help you use git and github to submit a PDD for review. You will need git installed on your computer. It is available for windows, mac, and linux. There will be an alternate guide for users of the Git GUI available in the future. For tips on writing a PDD, refer to the template.

## Clone the repository locally
The first step is to clone the repository containing all of the PDDs and the template. First, open the command line (bash, powershell, terminal, etc). Navigate the the location you want the working folder to be located.

```
cd ~/Desktop or cd ~/usr/bin/src
```

The next step is to clone the repository. That can be done using the following command

```
git clone https://github.com/RIT-Space-Exploration/SPEX-Standard-Proposal.git
```
Do not download the zip file from the main page. This will copy the files, but not the git history.

## Make a new branch of the repository.
Now, enter the repository folder
```
cd ./SPEX-Standard-Proposal
```
The next step is key. You need to make a new branch in the the git history. Think of it as a parallel history of the folder. We'll make changes here without disrupting any other users. When we're ready to combine our changes into the master branch. We will make a pull request.

```

## Copy the `COPY_ME` folder

## Edit the .tex file with the actual content of your PDD

## Generate the PDF from the .tex file

## Stage the folder containing the new PDD .tex and PDF files.

## Commit these files

## Push to Github

## Make a new Pull Request (PR)

## Review and update the PDD

## Merge the PDD into master