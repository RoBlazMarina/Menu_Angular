@echo off
title Gestor de Proyectos Angular - 2 DAW
color 0B

:: Puerto del servidor de desarrollo (cambialo aqui si hace falta)
set "PUERTO=4200"

set "SCRIPT_DIR=%~dp0"
if "%SCRIPT_DIR:~-1%"=="\" set "SCRIPT_DIR=%SCRIPT_DIR:~0,-1%"

set "CONFIG_FILE=%SCRIPT_DIR%\config.txt"
set "RUTA_ICONO=%SCRIPT_DIR%\Angular-icon.ico"

:: Si existe configuracion guardada, la carga
if exist "%CONFIG_FILE%" (
    set /p CARPETA_PROYECTOS=<"%CONFIG_FILE%"
)

:: Si no hay ruta guardada o la carpeta ya no existe, pide configurarla
if not defined CARPETA_PROYECTOS goto CONFIGURAR
if not exist "%CARPETA_PROYECTOS%" goto CONFIGURAR
goto CREAR_ACCESO

:CONFIGURAR
cls
echo ========================================================
echo      CONFIGURACION INICIAL - GESTOR DE ANGULAR
echo ========================================================
echo  No hay ninguna carpeta de proyectos configurada.
echo.
echo  [1] Seleccionar carpeta con ventana de Windows (Recomendado)
echo  [2] Pegar o escribir la ruta manualmente
echo.
set /p metodo="Elige una opcion (1-2): "

if "%metodo%"=="1" (
    for /f "usebackq tokens=*" %%F in (`powershell -NoProfile -Sta -Command "Add-Type -AssemblyName System.Windows.Forms; $f = New-Object System.Windows.Forms.FolderBrowserDialog; $f.Description = 'Selecciona la carpeta donde guardaras tus proyectos de Angular'; if($f.ShowDialog() -eq 'OK'){$f.SelectedPath}"`) do set "CARPETA_PROYECTOS=%%F"
) else (
    echo.
    set /p CARPETA_PROYECTOS="Pega la ruta completa de la carpeta: "
)

:: Limpia posibles comillas si el usuario uso "Copiar como ruta" en Windows
if defined CARPETA_PROYECTOS set "CARPETA_PROYECTOS=%CARPETA_PROYECTOS:"=%"

if not defined CARPETA_PROYECTOS goto CONFIGURAR
if not exist "%CARPETA_PROYECTOS%" mkdir "%CARPETA_PROYECTOS%"

:: Guarda la ruta elegida para futuras ejecuciones
echo %CARPETA_PROYECTOS%>"%CONFIG_FILE%"

:CREAR_ACCESO
:: Detecta el Escritorio real (funcione o no con OneDrive) y crea el acceso directo con icono
for /f "usebackq tokens=*" %%D in (`powershell -NoProfile -Command "[Environment]::GetFolderPath('Desktop')"`) do set "ESCRITORIO=%%D"
set "ACCESO_ESCRITORIO=%ESCRITORIO%\Gestor Angular.lnk"

if exist "%RUTA_ICONO%" (
    powershell -NoProfile -ExecutionPolicy Bypass -Command "$ws = New-Object -ComObject WScript.Shell; $s = $ws.CreateShortcut('%ACCESO_ESCRITORIO%'); $s.TargetPath = '%~f0'; $s.WorkingDirectory = '%CARPETA_PROYECTOS%'; $s.IconLocation = '%RUTA_ICONO%'; $s.Save()"
)

cd /d "%CARPETA_PROYECTOS%"

:MENU
cls
echo ========================================================
echo             GESTOR DE PROYECTOS ANGULAR
echo ========================================================
echo  Carpeta actual: %CARPETA_PROYECTOS%
echo.
echo  [1] Crear un proyecto nuevo (ng new)
echo  [2] Seleccionar un proyecto existente
echo  [3] Cambiar carpeta de proyectos
echo  [4] Salir
echo.
set /p opcion="Elige una opcion (1-4): "

if "%opcion%"=="1" goto NUEVO
if "%opcion%"=="2" goto EXISTENTE
if "%opcion%"=="3" goto CONFIGURAR
if "%opcion%"=="4" exit
goto MENU

:NUEVO
cls
set /p nombre="Escribe el nombre del nuevo proyecto (sin espacios): "
if "%nombre%"=="" goto NUEVO
call ng new %nombre%
cd /d "%CARPETA_PROYECTOS%\%nombre%"

:: Guarda el puerto en el proyecto para que "ng serve" lo use siempre
call ng config projects.%nombre%.architect.serve.options.port %PUERTO%

echo.
echo Abriendo en Visual Studio Code...
call code .
cmd /k
exit

:EXISTENTE
cls
echo ========================================================
echo                PROYECTOS DISPONIBLES
echo ========================================================
setlocal enabledelayedexpansion
set count=0
for /d %%D in (*) do (
    set /a count+=1
    set "proj[!count!]=%%D"
    echo  [!count!] %%D
)
echo.
if %count%==0 (
    echo No hay proyectos en esta carpeta todavia.
    pause
    endlocal
    goto MENU
)
echo  [0] Volver al menu
echo.
set /p sel="Numero del proyecto: "
if "%sel%"=="0" (
    endlocal
    goto MENU
)
set "elegido=!proj[%sel%]!"
if not defined elegido (
    endlocal
    goto EXISTENTE
)
endlocal & set "PROYECTO_FINAL=%elegido%"
cd /d "%CARPETA_PROYECTOS%\%PROYECTO_FINAL%"
cls
echo Abriendo %PROYECTO_FINAL% en Visual Studio Code...
call code .
echo.

:: Sincroniza las dependencias con el package.json
echo Instalando dependencias ^(npm install^)...
call npm install
echo.

:SUBMENU
cls
echo ========================================================
echo   PROYECTO: %PROYECTO_FINAL%
echo ========================================================
echo.
echo  [1] Arrancar servidor (ng serve, puerto %PUERTO%)
echo  [2] Ejecutar tests (ng test)
echo  [3] Solo abrir la terminal en el proyecto
echo  [4] Volver al menu principal
echo.
set /p accion="Elige una opcion (1-4): "

if "%accion%"=="1" goto SERVIR
if "%accion%"=="2" goto TESTS
if "%accion%"=="3" goto TERMINAL
if "%accion%"=="4" goto MENU
goto SUBMENU

:SERVIR
cls
echo Arrancando en http://localhost:%PUERTO% (Ctrl+C para parar)
echo.
call ng serve --port %PUERTO% --open
echo.
pause
goto SUBMENU

:TESTS
cls
echo Ejecutando tests... (Ctrl+C para parar)
echo.
call ng test
echo.
pause
goto SUBMENU

:TERMINAL
cmd /k
exit