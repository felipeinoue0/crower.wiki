create a command, file or folder

you can use interactive input:

    crower create

you can use available flags to modify before create command:

    crower create --name test
    crower create --alias t,tt
    crower create --exec "echo aaaaa"

## Examples: 

    crower create
    crower create com1 "'echo com1'"
    crower create --file "C:\Users\Test\Desktop\Test\new_file.txt"
    crower create --folder "C:\Users\Test\Desktop\Test\new_folder"