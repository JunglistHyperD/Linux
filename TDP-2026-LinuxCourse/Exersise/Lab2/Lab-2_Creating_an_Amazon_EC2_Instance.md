# Lab 2 – Creating an Amazon EC2 Instance

---

## 2. [Creating an Amazon EC2 Instance](https://app.qa.com/lab/create-your-first-amazon-ec2-instance/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

### Introduction

In this lab step, you will use the AWS Management Console to create, configure, and launch a Linux EC2 instance.

### Instructions

1. In the AWS Management Console search bar, enter _EC2_, and click the **EC2** result under **Services**:

   ![EC2 in the console search results](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250325142432-1-e889a305-3256-4736-ba79-0646212aaba1.png)

   You are placed in the EC2 Dashboard.

2. Since this may be your first exposure to the EC2 Dashboard, it's worth spending a minute or two learning a few important parts of the dashboard:

   ![EC2 Dashboard sections](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250325143557-2-73809ec6-74e2-4835-966c-0d7ed66b2a9e.png)

   Here is an explanation of the different sections of the dashboard:

   - Navigation links to additional EC2 resources and features are located in the left pane
   - **Resources**: Provides a high-level summary of current EC2 resource usage
   - **Launch Instance**: Offers a single click to start the process of launching a new EC2 instance
   - **Service Health**: A simple and quick way to view the high-level service health in your current AWS region
   - **Instance alarms**: Shows the status of any alarms you have set up
   - **Additional Information**: Context-sensitive help on Getting Started (with EC2) or a complete listing of all AWS documentation

   Next, you will begin launching a new Amazon EC2 instance.

3. In the **Launch instance** section, click **Launch instance**:

   ![Launch instance button](https://assets.platform.qa.com/bakery/media/uploads/blobid0-d8cd67f3-e4dd-4087-b91f-29336f88ae71.png)

   You will be directed to the **Launch an instance** wizard.

4. In the **Name and tags** section, observe the **Name** textbox.

   Specifying a name is optional. When you specify a name, a tag will be created with the key **Name** and the value will be the text that you supply.

   Additional tags can also be created here. Tags are specified as Key/Value pairs. They are not mandatory although, it is a good practice to add meaningful tags to your AWS resources in non-lab environments to stay organized.

   You can leave the tags empty for this lab.

5. In the **Application and OS Images** section, ensure **Amazon Linux** is selected under **Quick Start**:

   ![Application and OS Images – Quick Start](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250325144648-4-b02b3b16-f45c-434c-a936-58645ece2f3d.png)

   ![Amazon Linux AMI selected](https://assets.platform.qa.com/bakery/media/uploads/blobid1-cb3b298e-102d-4fd6-b8e7-ebc57332e210.png)

   As you can see, AWS provides many Amazon Machine Images (AMIs), including the most popular versions of Linux, macOS, and Windows, often in 32-bit and 64-bit variants and for different CPU architectures (such as x86 or arm).

   Some AMIs may have software packages, applications, or development tools installed as a part of the image. You can think of AMIs as the blueprint or DNA of the instance you plan to launch.

6. In the **Instance Type** section, make sure to select **t3.micro**:

   ![t3.micro instance type](https://assets.platform.qa.com/bakery/media/uploads/blobid0-9bbf792f-e786-476e-8a30-23b7c62125c4.png)

   For the currently selected instance type, the text inside the box provides a helpful summary of the hardware resources, including:

   - The instance type family
   - The number of virtual CPUs
   - The memory size
   - On-demand pricing information

7. In the **Key Pair** section, to begin creating a new key pair, click **Create new key pair**:

   ![Create new key pair link](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326095035-1-cf6cb81f-0346-44ae-941b-8bac0fab91fe.png)

   A dialog box named **Create key pair** will display.

   A key pair is a cryptographic key that you can use to access your instance once it has been launched. To keep your AWS-hosted infrastructure secure, access control and key pair management are important to understand.

8. In the **Key pair name** textbox, enter the following, leaving the other options at their default, and click on **Create key pair**:

   ```text
   lab-key-pair
   ```

   ![Create key pair dialog](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326095325-2-15c22af8-1d53-41e0-9849-8c6e843699fa.png)

   ![Key pair download](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326095354-3-3bbb3fb9-4698-4cec-9739-1bd64e3b1b3d.png)

   Your browser will begin downloading a file named **lab-key-pair.pem** to your local system. In most web browsers you can click **Save** to save the file in your downloads folder.

   The file contains a private key. As the name suggests, this key should be carefully managed as anyone who possesses a copy will be able to connect to the EC2 instance using Secure Sockets Shell (SSH).

   After saving the file in your web browser, you will be on the **Launch an instance** form again, and you will see the **Key pair name** field populated with the **lab-key-pair** you just created.

9. Observe the **Network settings** section, and ensure that the **Allow SSH traffic from** box is ticked:

   ![Network settings – Allow SSH traffic](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326100201-4-5106c777-cd96-419e-a9e6-3f08d6894497.png)

   When using the EC2 console to create an instance, the default configuration of an Amazon EC2 instance will accept SSH traffic from any public internet IP address. The IP range **0.0.0.0/0** denotes any public IP address. In addition, the security group created will allow traffic on port 22, the default port for SSH.

   This setting is appropriate for the purposes of this lab, you will access the instance later in the lab. But be aware that giving instances public SSH access is frowned upon and considered a bad security practice. You can see a warning at the bottom of the **Network settings** section:

   ![Public SSH access warning](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326100947-5-e68eaa55-8341-4858-a552-bb8f4d4a951b.png)

   > **Tip:** A handy feature for testing purposes is to select **My IP** from the **Source** drop-down. That will restrict SSH access to only your current IP address. In network environments with Dynamic Host Configuration Protocol (DHCP), multiple routers or firewalls, and other features that make IP addresses subject to change, this setting is not a permanent security feature. However, it can be a helpful feature while you perform various tests using your EC2 instance.

   Most Amazon EC2 instances are created using the AWS application programming interface (API), language-specific AWS software development kits (SDKs), or infrastructure-as-code (IaC) tools such as AWS CloudFormation or Terraform. When creating instances this way, public SSH access is not a default option and needs to be opted into through configuration.

10. In the **Configure storage** section, ensure the default values of **8 GiB** and **gp3 Root volume** are selected:

    ![Configure storage – 8 GiB gp3](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326101521-6-28cdcb43-7d0c-43c1-a9b7-ef62e9a6b988.png)

    The default values work fine here. There is no need to add additional volumes, encrypt volumes, or change any other settings. Note that this is where you can change storage settings if needed.

11. To see more configuration options, click **Advanced details** to expand this section and make sure the **Credit specification** is set to **Standard**:

    ![Attention Warning](https://raw.githubusercontent.com/cloudacademy/lab-content-snippets/main/gifs/animated-warning.gif)

    > **WARNING:** Make sure the **Credit specification** is set to **Standard**, otherwise you WILL be banned from the lab.

    ![Advanced details expanded](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326101623-7-91f2c189-1c07-49b1-bf9d-5713a8fa078d.png)

    ![Credit specification – Standard](https://assets.platform.qa.com/bakery/media/uploads/blobid0-10de24f0-4e13-4226-9801-67ad0cde51f1.png)

    In **Advanced details**, you can customize various settings. Take a moment to explore the available options, but leave all settings at their default values for now.

    If you are interested in any particular field, click **Info** next to the field name. A basic description of the option will appear on the right. To close the description, click **>** in the top right:

    ![Info panel](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326101914-8-6eccb591-9f21-48e1-89a2-6382a1d2ac31.png)

    To summarize a few key points at this stage:

    - You will launch a single instance
    - The QA lab platform has created a default VPC (Virtual Private Cloud) for you to launch your instance into
    - The EC2 service will launch the instance into one of several subnets in the US West (Oregon) region

12. Review the **Summary** section on the right, and click **Launch instance** when ready:

    ![Summary panel – Launch instance](https://assets.platform.qa.com/bakery/media/uploads/blobid0-a3c3f40c-0ea6-4606-afb7-b8707c487fc7.png)

    You will be taken to a confirmation page, and you will briefly see a blue notification while the instance is launching, before a green success message:

    ![Launch success message](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326102215-10-bdb82eac-238c-4e16-97ce-58861463ac6e.png)

    This success message contains the identifier for your newly launched instance. Instance identifiers are unique, yours will be different from the one shown above.

13. To move to the **Instances** page of the Amazon EC2 console, in the bottom right, click **View all instances**:

    ![View all instances button](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326102328-11-999fce38-7b9f-4dd8-9105-0c4aa3001ce5.png)

    You will see your instance listed in the **Instances** table:

    ![Instances table](https://assets.platform.qa.com/bakery/media/uploads/blobid1-b981265a-12d6-4726-9762-77d02c0c0f6d.png)

14. To view details of your instance, select it by clicking the checkbox in the table:

    ![Instance selected](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326102544-13-71e2400e-2ce7-49a5-8d05-bef6212682f5.png)

    Below the instances table, you will see a row of tabs with **Details** selected, showing information about your instance:

    ![Instance Details tab](https://assets.platform.qa.com/bakery/media/uploads/blobid2-06e27c67-7cf0-4e0a-ae46-db1bb6975aed.png)

    > **Warning:** If you see any red errors on any of the tabs, you can safely ignore them. They indicate a lack of permissions, you only have the permissions necessary to complete this lab.

    The **Details** tab contains a wealth of information on your instance. When you launch an instance, its initial **Instance state** defaults to **Pending**. After the instance starts, its **Instance state** transitions to **Running**, and it receives a **Public IPv4** address and **Public IPv4 DNS** name. It typically takes about 30 seconds for the AWS Linux instance to transition to a running state.

Congratulations, you just launched your first EC2 instance!

### Summary

In this lab step, you launched an EC2 instance. You learned key areas of configuration for your EC2 instance using the Launch Instance wizard. Although many configuration options were left at their default values, you should have a pretty good understanding of the type of configuration options available to you within the wizard.

Now that you have a running instance, you can treat it as any other Linux host. You can connect to it, install and configure software, develop applications, and perform other tasks.

> **Note:** In this lab step you learned how to generate your own SSH key pair for connecting to a running Linux instance. It is important to learn the mechanics behind accomplishing this. However, the QA lab platform generates both a PEM and PPK formatted key pair. It is made available to you for the sake of convenience in the **Credentials** section of the QA lab platform window. This is where you initially copied your random student account password used for signing into the AWS console. In other labs, you may be directed to use an existing key (the one generated for you), not create your own key prior to launching an instance.

---

## 3. [Connecting to the Virtual Machine using EC2 Instance Connect](https://app.qa.com/lab/create-your-first-amazon-ec2-instance/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

```text
35.167.238.72
```

### Introduction

In this lab step, you will connect to an EC2 instance using EC2 Instance Connect and access a shell.

### Instructions

1. In the AWS Management Console search bar, enter _EC2_, and click the **EC2** result under **Services**:

   ![EC2 in the console search results](https://assets.platform.qa.com/bakery/media/uploads/blobid0-01ef7088-841a-4c4f-a244-ed98b242255a.png)

2. To see available instances, click **Instances** in the left-hand menu:

   ![Instances in the left-hand menu](https://assets.platform.qa.com/bakery/media/uploads/blobid1-384401eb-e7b6-45c3-ac37-0e72f450d958.png)

   The instances list page will open, make sure the instance is in **Running** state and the **Status check** is **...passed**:

   ![Instance running, status checks passed](https://assets.platform.qa.com/bakery/media/uploads/blobid1-5cd12dff-3235-4e32-85dc-c7df5151784e.png)

3. Right-click the instance, and click **Connect**:

   ![Right-click – Connect](https://assets.platform.qa.com/bakery/media/uploads/blobid1-b640071e-be8b-49a2-8edf-219c76eaaa48.png)

   The **Connect to instance** form will load.

4. On the **Connect to Linux instance** page, ensure that **EC2 Instance Connect** is selected as the connection method:

   ![EC2 Instance Connect selected](https://assets.platform.qa.com/bakery/media/uploads/blobid1-5507df4c-5034-435e-aefa-de83a3db1faf.png)

5. In the **Username** textbox, if it is empty, enter _ec2-user_:

   ![Username – ec2-user](https://assets.platform.qa.com/bakery/media/uploads/blobid6-c8ef63c9-c5f9-4b29-9fb7-4a6b7e0ceaf5.png)

   > **Note:** Ensure there is no space after ec2-user or connect will fail.

6. To open a browser-based shell, click **Connect**:

   ![Connect button](https://assets.platform.qa.com/bakery/media/uploads/blobid7-87e20210-9659-4f48-a616-a14048a3b174.png)

   A browser-based shell will open in a new window ready for you to use.

> **NOTE:** The next two lab steps:
>
> - Converting a PEM Key to a PPK Key (Windows Users Only)
> - Connecting to an Instance Using SSH
>
> explain how to connect to your EC2 instance from your local computer. One for Windows users (using **PuTTY**) and another for Linux/macOS users (using the **Terminal**).
>
> These steps are **optional** for this specific lab, as the browser-based connection is sufficient to complete the exercises. However, we advise you to familiarise yourself with these methods. In a professional environment, connecting via a local terminal is standard practice, and the AWS browser-based console may not always be available. Understanding this process is a valuable skill for real-world scenarios.

---

## 4. [Converting a PEM Key to a PPK Key (Windows Users Only)](https://app.qa.com/lab/create-your-first-amazon-ec2-instance/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

### Introduction

![PuTTYgen](https://assets.platform.qa.com/bakery/media/uploads/blobid0-bebc553d-fdc6-458a-b8a1-8a91ed6d8eb9.png)

> **Note:** This step is only required for Windows users who do not have a default SSH client.
> If you're using macOS, Linux, or the latest build of Windows 10 or Windows 11, you can use the downloaded PEM file directly — in that case, skip this step and proceed to the next one.

Connecting to a running Linux instance using an SSH client requires a public/private key pair. Older builds of Windows 10 (prior to the April 2018 Update) and earlier do not include a built-in SSH client. PuTTY is a commonly used SSH client that is free to download and use. However, PuTTY does not support the PEM (Privacy Enhanced Mail) key format used by AWS. Therefore, the PEM key file must be converted to the PPK (PuTTY Private Key) format. Fortunately, PuTTYgen — also free to download and use — can convert PEM files to PPK format.

### Instructions

1. If you do not already have PuTTYgen, download the PuTTYgen executable from the following link: [PuTTYgen](https://the.earth.li/~sgtatham/putty/latest/w32/puttygen.exe).

   > **Note:** [QA lab platform enterprise accounts also provide an enterprise bridge feature](https://support.platform.qa.com/hc/en-us/articles/360044562991-Enterprise-Bridge-Function) that allows you to bypass corporate network and software installation policies that may otherwise prevent you from completing this lab step.

2. Start PuTTYgen. (no installation is required)

3. Click **Load** and browse to the location of the private key file that you want to convert (for example keypair.pem). By default, PuTTYgen displays only files with a .ppk extension. You'll need to change the drop-down adjacent to **File name** to **All Files** in order to see your PEM file:

   ![PuTTYgen – All Files filter](https://assets.platform.qa.com/bakery/media/uploads/lab-step/blobid2-33284b50-e60d-4adc-9ca0-80400a29ba75.png)

4. Select your .pem key file and click **Open**. PuTTYgen displays the following message:

   ![PuTTYgen – key imported message](https://assets.platform.qa.com/bakery/media/uploads/lab-step/blobid4-183da0e6-7348-4594-8dd0-69ea3f7056df.png)

5. Click **OK**. PuTTYgen displays a dialog with information about the key you loaded, including the public key and the fingerprint.

6. Click **Save private key** to save the key in PuTTY's format. Do NOT select a passphrase. (Additional security is not required.) Be sure to save your private key somewhere secure.

### Summary

Now you are ready to use PuTTY for connecting to the running Linux instance created in a previous lab step. The PuTTY SSH client will use the key pair format it requires for the private key to connect to the instance. The running Linux instance already has the public key on it.

---

## 5. [Connecting to an Instance Using SSH](https://app.qa.com/lab/create-your-first-amazon-ec2-instance/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

### Introduction

To manage a remote Linux server, you must employ an SSH client. Secure Shell (SSH) is a cryptographic network protocol for securing data communication. It establishes a secure channel over an insecure network. Common applications include remote command-line login and remote command execution.

Linux distributions and macOS ship with a functional SSH client that accepts standard PEM keys. Windows does not ship with an SSH client. Therefore, this lab step includes instructions for users running Linux/macOS _and_ Windows on their local host. Only one of them is required depending on your local operating system.

> **Note:** [QA lab platform enterprise accounts also provide an enterprise bridge feature](https://support.platform.qa.com/hc/en-us/articles/360044562991-Enterprise-Bridge-Function) that allows you to bypass corporate network and software installation policies that may otherwise prevent you from completing this lab step.

### Instructions (Linux / macOS Users)

1. Open your Terminal application.

2. Run the following ssh command:

   ```bash
   ssh -i /path/to/your/keypair.pem user@server-ip
   ```

   - `server-ip` is the Public IP of your server, found on the **Details** tab of the running instance in the EC2 Console
   - `user` is the remote system user (ec2-user for Amazon Linux) that will be used for the remote authentication. In this lab, you must use **ec2-user**.

   Note that the Amazon Linux AMIs typically use `ec2-user` as a username. Other popular Linux distributions use the following user names:

   - Debian: admin
   - RedHat: ec2-user
   - Ubuntu: ubuntu

   Assuming that you selected the Amazon Linux AMI, your assigned public IP is 123.123.123.123, and your keypair (named "keypair.pem") is stored in /home/youruser/keypair.pem, the example command to run is:

   ```bash
   ssh -i /home/youruser/keypair.pem ec2-user@123.123.123.123
   ```

   > **Note:** You can find the Public IP in the Amazon EC2 console, after selecting the available EC2 instance.

   > **Important!** Your SSH client may refuse to start the connection, warning that the key file is unprotected. You should deny the file access to other system users by changing its permissions. From the directory where the public key is stored on your local machine, issue the following command and then try again:

   ```bash
   chmod 400 /home/youruser/keypair.pem
   ```

   The change mode (`chmod`) command shown above will change the permissions on your private key file so only you can read it. No other users on the system can modify, or even read it.

   ![SSH session connected](https://assets.platform.qa.com/bakery/media/uploads/blobid0-153d8492-a7b6-4641-ac04-b367c389db2f.png)

   > **Tip:** The **Instances** page provides a helpful shortcut for connecting to a Linux instance. Select the running instance and click the **Connect** button. It will formulate an example `ssh` command for you, including the required key name and public IP address. However, it is still useful to learn the basics of manually using the `ssh` command.

### Instructions (Windows Users)

Windows has no SSH client, so you must install one. This part of the lab step will use PuTTY (freely available [here](http://www.putty.org/) on their website) and a previously converted PEM key (converted to PPK using PuTTYgen).

1. Open PuTTY and insert the EC2 instance public IP Address in the **Host Name** field:

   ![PuTTY – Host Name](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20230206152750-1-456c2d97-f1eb-4955-b249-bce716cfb94b.png)

   > **Note:** You can find the Public IP in the AWS EC2 console, after selecting the available EC2 instance.

2. Navigate to **Connection** > **SSH** > **Auth** > **Credentials** in the left pane, click **Browse...** under **Private key file for authentication**, double-click the PPK file you created with PuTTYgen, and click **Open**:

   ![PuTTY – private key file for authentication](https://assets.platform.qa.com/bakery/media/uploads/blobid1-dc403850-bede-4a6e-9603-2944f1a69425.png)

   After a few seconds, you will see the authentication form.

3. Log in as the _ec2-user_ and you will see the EC2 server welcome banner and be placed in the Linux shell:


![[Pasted image 20261128115024.png]]
   

---

## 6. [Getting Amazon EC2 Instance Metadata](https://app.qa.com/lab/create-your-first-amazon-ec2-instance/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

### Introduction

You are ready to send the first commands to your EC2 Linux instance.

In this lab step, you will check the EC2 instance metadata available from within the instance itself.

Instance metadata is data about your instance that you can use to configure or manage the running instance. To obtain the instance metadata you will use the curl command-line tool. cURL (Client URL) is a free, open-source project, and it is already loaded on your instance. cURL is a great way to transfer data using one of its supported protocols (such as HTTP).

### Instructions

1. Before we access the EC2 instance metadata, we must create a token with the following command:

   ```bash
   TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
     -H "X-aws-ec2-metadata-token-ttl-seconds: 3600")
   echo $TOKEN
   ```

   ![Token created](https://assets.platform.qa.com/bakery/media/uploads/blobid3-92401fc8-4503-4a83-a287-715b65708147.png)

   > **Note:** The commands shown in this lab step use a `\` character to split the curl command up over multiple lines for easier readability.

   The IP address `169.254.169.254` is a special-use address to return metadata information tied to EC2 instances.

   You have created a token that you will use to access the metadata API. You have stored the token in a Bash variable named `TOKEN`. You will re-use this token throughout this lab step.

2. List all instance metadata by issuing the following command:

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/
   ```

   ![Metadata listing](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326122007-17-e633ceda-aef7-4520-aad5-2ab0ead9d254.png)

   The output at the top is information about the HTTP request performed by the CURL command-line tool. The following list of names relates to specific pieces or types of available metadata.

   To extract specific metadata, you can append keywords to the end of the HTTP path URL provided in the curl request.

   For example, you can easily check the list of security groups attached to the instance, the instance's identifier, the hostname, or the AMI identifier.

   Here is an explanation of the CURL options you are using:

   - `-w`: Write output to standard output (also known as STDOUT in Linux)
   - `-H`: Supply the token you generated previously as a HTTP header
   - `-v`: Instructs CURL to be verbose and print more output

3. Enter the following commands to view specific pieces of metadata associated with your running instance:

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/instance-type
   ```

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/security-groups
   ```

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/ami-id
   ```

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/hostname
   ```

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/instance-id
   ```

   ![Instance type output](https://assets.platform.qa.com/bakery/media/uploads/blobid5-b8b849b4-f355-4333-b4a1-31735793dbc4.png)

   The screenshot above shows the output for the first command, that retrieves the instance type.

4. Enter the following command to get the public SSH key of the attached key pair using the public-keys metadata:

   ```bash
   curl -w "\n" -H "X-aws-ec2-metadata-token: $TOKEN" -v \
     http://169.254.169.254/latest/meta-data/public-keys/0/openssh-key
   ```

   ![Public SSH key output](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326123731-20-a06da1f3-8a19-462f-b217-ad38023032e0.png)

### Summary

In this lab step, you learned how you can obtain instance metadata. This metadata can be extremely useful if you are automating the setup of new instances.

---

## 7. [Terminating an Amazon EC2 Instance](https://app.qa.com/lab/create-your-first-amazon-ec2-instance/session-page/?context_id=8&context_resource=lp&program=7f18f7cf-ddca-4ad9-b615-5d6178b01496#)

### Introduction

AWS bills EC2 usage per second in most cases. Although the QA lab platform will clean up this lab environment for you, it's good to learn how to stop or terminate an instance from the AWS console.

When you are sure you no longer need an instance, you can terminate it. The specific instance and the data on the root volume (system disk) is not recoverable (by default) however. So be sure you don't need it before terminating an instance. If you stop an instance, you can start it again later (and access data on all the disks).

In this lab step, you will terminate a running EC2 instance.

### Instructions

1. [Navigate to the Amazon EC2 console in your web browser.](https://us-west-2.console.aws.amazon.com/ec2/home?region=us-west-2#Home:)

2. To navigate to the **Instances** page, click **Instances** in the left-hand menu:

   ![Instances in the left-hand menu](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142312-1-d8c0c5c6-a17f-46fa-8d5c-297be944b58c.png)

3. Select your running instance in the **Instances** table:

   ![Instance selected](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142336-2-8ef93d6b-c6f1-413a-9370-8ec5ba6fca3a.png)

4. To begin terminating the instance, at the top, click **Instance state**, and click **Terminate (delete) instance**:

   ![Instance state menu](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326124919-23-804a1d1d-d4b9-44c7-ac4d-6424a7f28b0f.png)

   ![Terminate (delete) instance option](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142410-3-44428360-b85f-4d1f-bf84-a3888c4fdd63.png)

   You will see a dialog box appear asking you to confirm that you want to terminate this instance.

   Notice the warning about the potential to lose data:

   ![Data loss warning](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142432-4-c477f38d-8852-44ac-b262-f914450bd047.png)

5. To confirm that you want to terminate the instance, click **Terminate (delete)**:

   ![Terminate (delete) confirmation](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142455-5-15af53e3-7dd7-4551-96bf-3586da04de38.png)

6. Watch as the **Instance state** transitions from **Running** to **Shutting-down** and finally to **Terminated**:

   ![Instance shutting down](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142528-6-f275e8c1-be72-40aa-b4b8-223567c67f3f.png)

   ![Instance terminated](https://assets.platform.qa.com/bakery/media/uploads/content_engine/image-20250326142605-7-30abfd84-f437-4be9-95e7-c9514dba7051.png)

   Your instance has been terminated and the data stored on its root volume has been deleted.

### Summary

In this lab step, you terminated your running EC2 Linux instance. Any open connections to the instance were severed. You learned more about the state of your instance as it transitions, along with the main difference between stopping and terminating an instance.

By completing this lab successfully, you have:

- Explored the Amazon EC2 console
- Launched a new Amazon EC2 instance with a custom key pair
- Connected to your EC2 instance
- Explored the metadata available from within an instance
- Terminated an Amazon EC2 instance
