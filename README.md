## rmentn
(short for **remove by mention**) allows you to recursively delete files and directories by name

## Installation
```shell
git clone https://github.com/wrouruy/rmentn.git
cd rmentn
sudo make install
```

## Usage
```shell
rmentn [directory] [target] [arg]
```
### Example
```shell
$ tree
.
├── foo
│   └── bar.txt
├── logs.txt
└── readme.md

$ rmentn . '*.txt' -fyv
deleted: ./logs.txt
deleted: ./foo/bar.txt

$ tree
.
├── foo
└── readme.md
```
> - `-f`: files only
> - `-y`: auto confirm
> - `-v`: verbose


## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
