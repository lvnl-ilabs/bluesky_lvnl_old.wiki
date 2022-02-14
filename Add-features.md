When you want to add a feature/functionality to the iLabs BlueSky version, you should do this in a seperate branch. A new branch is basically a copy of the `master` branch. By creating a new branch, you prevent interfering with others that are working on BlueSky and you ensure that you always have a working program, namely the `master` version. After you fully tested your new feature, you can merge your branch into the `master` branch.

# Creating a new branch
Follow the following steps to create a new branch:
1. Go to the tab `Code` and click on the branch button.

![image](https://user-images.githubusercontent.com/93335573/153594219-a03d0002-cd20-463d-ac01-dd1d3985a30f.png)

2. Give the new branch a (useful) name by typing the name in the _Find or create a branch..._ field.
3. Click on _Create branch:_.

![image](https://user-images.githubusercontent.com/93335573/153594594-cbf79934-318c-4e2d-bbbe-35fa0c64a675.png)

# Merging a branch
Merging branches can be done using GitHub, which is explained below, but it can also be done in for example PyCharm (click [here](https://www.jetbrains.com/help/pycharm/apply-changes-from-one-branch-to-another.html) to see how to do this).
1. Go to the tab `Pull requests` and click on _New pull request_.

![image](https://user-images.githubusercontent.com/93335573/153595626-29badb3b-eb5d-4300-b7e4-9b6697e9e277.png)

2. Set the _base repository_ from `TUDelft-CNS-ATM/bluesky` to `ilabs-kdc/bluesky`.

![image](https://user-images.githubusercontent.com/93335573/153596138-889b0b71-15e4-4b15-a6f6-78c86af6c6a3.png)

3. Set _compare_ from `master` to the name of your branch.

![image](https://user-images.githubusercontent.com/93335573/153596540-83f9f3d5-30ca-43d0-b198-fdd6e48b0fa5.png)

4. If it shows the message _Able to merge._, you can click on _Create pull request_. If it shows the message _Can’t automatically merge._, it is wise to first merge the `master` branch into your own branch. This can be done for example within your IDE (e.g. PyCharm) and resolve the conflicts there. How this can be done in PyCharm is explained [here](https://www.jetbrains.com/help/pycharm/apply-changes-from-one-branch-to-another.html). When you do this make sure that you pull the most recent version of the `master` branch from the repository. After doing this, you can follow the previous steps again and if everything went right it should show the message _Able to merge._.

![image](https://user-images.githubusercontent.com/93335573/153596931-f684ab4f-a644-44f9-96d2-cdf3f1b7786d.png)

![image](https://user-images.githubusercontent.com/93335573/153596975-d705d4c7-438d-4a22-9ef7-ec4c89461de1.png)

![image](https://user-images.githubusercontent.com/93335573/153597316-e9316aec-52a8-4c91-9feb-0449b6c51ecc.png)

5. Optionally you can add a description of your feature/functionality and click on _Create pull request_.

![image](https://user-images.githubusercontent.com/93335573/153598841-f42c1585-097c-4bcd-9861-b42f5c70b4a6.png)

6. When you are working with multiple people on a project, the others now have the possibility to review and comment on your work. When everyone agrees with your work, or when you are just working alone on this project, you can click on _Merge pull request_ and then your branch is merged with the `master` branch. You can then safely delete your branch (since all changes are now applied in the `master` branch).

![image](https://user-images.githubusercontent.com/93335573/153604397-e6aa9f81-e263-48db-9e07-b16a71e7ab59.png)

