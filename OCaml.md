# Study



## OCaml: ターミナル出力

stdin, stdout, stderr を使用可能。
````ocaml
# stdin, stdout, stderr;;
- : in_channel * out_channel * out_channel = (<abstr>, <abstr>, <abstr>)
````

output_char
````ocaml
# output_char stdout 'a';;
a- : unit = ()
````

output_string
````ocaml
# output_string stdout "こんにちは\n";;
こんにちは
- : unit = ()
````

output
````ocaml
# output stdout "12345" 0 3;;
123- : unit = ()
````

print_string
````ocaml
# print_string "こんにちは\n";;
こんにちは
- : unit = ()
````

print_endline
````ocaml
# print_endline "こんにちは";;
こんにちは
- : unit = ()
# print_endline @@ string_of_int 0;;
0
- : unit = ()
````

print_int
````
# print_int 0;;
0- : unit = ()
````

print_newline
````ocaml
# print_newline;;
- : unit -> unit = <fun>
````

Printf.printf
````ocaml
# Printf.printf "%s\n" "こんにちは";;
こんにちは
- : unit = ()
````

## OCaml: ターミナル入力

input_char
````ocaml
# let a = input_char stdin;;
a
val a : char = 'a'
````

input_line
````ocaml
# let ln = input_line stdin;;
hello
val ln : string = "hello"
````

input
````ocaml
# let buf = "12345";;
val buf : string = "12345"
# input stdin buf 1 2;;
ab
- : int = 2
#   buf;;
- : string = "1ab45"
````

read_line
````ocaml
# let ln = read_line ();;
hello
val ln : string = "hello"
````
