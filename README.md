
@echo off
set "SCRIPT=%~dp0script.bat"

(
    echo @echo off
    echo start "" cmd.exe /k "cd /d ""%%~dp0"" ^&^& bash script.sh"
) > "%SCRIPT%"

echo Created: %SCRIPT%
start "" cmd.exe /c "%SCRIPT%"

