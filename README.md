<h1>Automated Active Directory User Creation (PowerShell)</h1>

This project demonstrates the use of PowerShell to automate the creation of multiple user accounts within Active Directory. In a corporate environment, manual entry is prone to error; this script ensures consistency by importing user data directly from a CSV file and placing them into the correct Organizational Units (OUs).

<h2>Technical Stack</h2>

- Microsoft Azure (Virtual Machines)
- Windows Server 2022 (Active Directory Domain Services)
- **Windows 10 (Client Workstation)
- PowerShell (Scripting Language)
- Windows Server 2022
- Windows 10 Pro
- Active Directory Users and Computers (ADUC)

<h2>Project Summary</h2>
The goal of this project was to simulate a real-world "onboarding" scenario. I configured a Domain Controller, created a custom Organizational Unit structure, and executed a PowerShell script to bulk-import users from a CSV file.

- Languages Used: PowerShell
- Technologies Used: Active Directory, ISE (Integrated Scripting Environment)

<h2>Prerequisites</h2>
<h3>Disabled Windows Firewall in Domain Controller via Powershell to facilitate ICMP connectivity and domain join testing between DC and Client VM</h3>
<img width="1587" height="835" alt="image" src="https://github.com/user-attachments/assets/252ae580-1fdf-4dd5-a53e-95e56cc3c990" />
*Notice I forgot 'False' at the end of the first command

<h3>Tested the Connectivity between DC and Client, then verified that Client's DNS is set to DC's Private IP address</h3>
<img width="1521" height="802" alt="Connectivity and DNS Test" src="https://github.com/user-attachments/assets/0e5905d4-5396-42ac-b655-51a4707de038" />

<h3>Install Actived Directory</h3>
<img width="1707" height="932" alt="Install ADDS" src="https://github.com/user-attachments/assets/7a934037-5db2-42e0-b942-04a5f93b247a" />

<h2>High-Level Steps</h2>

<h3>1. Active Directory Setup</h3>

<img width="1668" height="877" alt="Configure new Forest and Domain" src="https://github.com/user-attachments/assets/01ac2e26-0af0-4efc-b831-6063a790e829" />

- Configured a new forest and domain.

<img width="1506" height="816" alt="Create OU_EMPLOYEES" src="https://github.com/user-attachments/assets/2215a9f2-ec34-4419-a3f2-8e9cea2edea9" />

- Created an Organizational Unit (OU) specifically for the new hires (e.g., "_EMPLOYEES").

<img width="1543" height="787" alt="Admin Config" src="https://github.com/user-attachments/assets/c5eb5252-dc67-45cf-b46e-c374fea31815" />

- Created a dedicated OU and a Domain Administrator account to demonstrate secure identity management and group inheritance.

<img width="1588" height="857" alt="Security Policy Adjustment" src="https://github.com/user-attachments/assets/abbae5d1-ca7a-4cbd-b13b-a6dc89d348b8" />

- Set up remote desktop so that simulated employees could access their workstations.

<img width="1612" height="816" alt="Script Execution and Bulk Provisioning" src="https://github.com/user-attachments/assets/63c31ab6-72da-4052-a4a0-13212cc05a1b" />

- Captured the PowerShell ISE during an execution, demonstrating the loop processing data and simulating over 10,000 employees.

<h3>2. The PowerShell Script</h3>
I utilized a script that performs the following actions:
- Randomzied String Generation: The script uses an array of consonants and vowels to programmatically generate unique first and last names.
- Security Objects: It converts plain-text passwords into **Secure Strings**, which is a requirement for the `New-ADUser` cmdlet to ensure security during the creation process.
- Dynamic Distinguished Names: The script uses `$(([ADSI]"").distinguishedName) to automatically detect the domain path, making the script portable across different lab environments.
- Iterative Looping: A `while` loop is used to scale the creation process to 10,000 objects without manual intervention.
<details>
  <summary>
    <b>Click to expand: Full Powershell User Creation Script</b>
  </summary>
   # ----- Edit these Variables for your own Use Case ----- #
$PASSWORD_FOR_USERS   = "Password1"
$NUMBER_OF_ACCOUNTS_TO_CREATE = 10000
# ------------------------------------------------------ #

Function generate-random-name() {
    $consonants = @('b','c','d','f','g','h','j','k','l','m','n','p','q','r','s','t','v','w','x','z')
    $vowels = @('a','e','i','o','u','y')
    $nameLength = Get-Random -Minimum 3 -Maximum 7
    $count = 0
    $name = ""

    while ($count -lt $nameLength) {
        if ($($count % 2) -eq 0) {
            $name += $consonants[$(Get-Random -Minimum 0 -Maximum $($consonants.Count - 1))]
        }
        else {
            $name += $vowels[$(Get-Random -Minimum 0 -Maximum $($vowels.Count - 1))]
        }
        $count++
    }

    return $name

}

$count = 1
while ($count -lt $NUMBER_OF_ACCOUNTS_TO_CREATE) {
    $firstName = generate-random-name
    $lastName = generate-random-name
    $username = $fisrtName + '.' + $lastName
    $password = ConvertTo-SecureString $PASSWORD_FOR_USERS -AsPlainText -Force

    Write-Host "Creating user: $($username)" -BackgroundColor Black -ForegroundColor Cyan
    
    New-AdUser -AccountPassword $password `
               -GivenName $firstName `
               -Surname $lastName `
               -DisplayName $username `
               -Name $username `
               -EmployeeID $username `
               -PasswordNeverExpires $true `
               -Path "ou=_EMPLOYEES,$(([ADSI]`"").distinguishedName)" `
               -Enabled $true
    $count++
}
</details>

<h3>3. Verification</h3>

<img width="1662" height="868" alt="Successfully populated users in AD" src="https://github.com/user-attachments/assets/bd5612aa-0580-498e-a004-79129ee850a0" />

- Verified that all users from the CSV were successfully populated in Active Directory.

<img width="1647" height="832" alt="Successful login under random user" src="https://github.com/user-attachments/assets/ae80c0a7-7603-4bb2-a283-4e6fb2e422b8" />

- Tested a login from a Windows 10 client machine using one of the new accounts.

**Key Takeaways**
- Scalability: Demonstrated how to scale IT operations by automating a task that would take days to do manually.
- Network & Identity: Gained a deep understanding of how DNS, Firewalls, and Active Directory work together to manage a private network.
- Documentation: Maintained technical logs and visual evidence to verify system integrity at every stage of the deployment.

