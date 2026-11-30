# Get a list of user profiles under C:\Users\ (excluding 'Public')
$Users = Get-ChildItem "C:\Users\" | Where-Object { $_.Name -ne 'Public' } | Select-Object -ExpandProperty Name

# Iterate through each user's profile
foreach ($User in $Users) {
    try {
        Write-Output "Searching User $User"

        # Construct the user's profile path
        $ProfilePath = "$env:SystemDrive\Users\$User\AppData\Roaming"

        # Check if Zoom is installed in the user's profile
        $ZoomInstalled = Test-Path -Path (Join-Path $ProfilePath 'Zoom\bin')

        # Check if Zoom is installed in the Program Files directory
        $ZoomInstalled2 = Test-Path -Path "C:\Program Files\Zoom\bin"

        if ($ZoomInstalled -or $ZoomInstalled2) {
            # If Zoom is detected, exit with code 1 so CleanZoom runs
            Write-Output "Detected Zoom on $User's PC"
            Exit 1
        }
    } catch {
        # Handle any exceptions and log the error
        Write-Output "Error checking $User's profile: $_"
        Exit 1
    }
}

if (!($ZoomInstalled -or $ZoomInstalled2)) {
    # If Zoom is not detected, print a message and exit with code 0 (success)
    Write-Output "Not Detected Zoom on any User's PC"
    Exit 0
}

# If no detection occurred, exit with code 1 (failure)
Exit 1
