### InstallShield ###
from: http://stackoverflow.com/questions/8681252/programmatically-extract-contents-of-installshield-setup-exe/8694205#8694205

MSI Based (may not result in a usable image for an InstallScript MSI installation):

    setup.exe /a /s /v"/qn TARGETDIR=\"choose-a-location\""

    or, to also extract prerequisites (for versions where it works),
    setup.exe /a"choose-another-location" /s /v"/qn TARGETDIR=\"choose-a-location\""

InstallScript based:

    setup.exe /s /extract_all

Suite based (may not be obvious how to install the resulting files):

    setup.exe /silent /stage_only ISRootStagePath="choose-a-location"

