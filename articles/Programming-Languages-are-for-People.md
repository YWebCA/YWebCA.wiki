## What is computer science?

In short: computer science is the invention and application of algorithms, where an algorithm is the procedure of math and logic that makes computers solve a problem. Computer engineering is making the computers that run that math. Software engineering uses the problems solved by computer science and the machines made by computer engineering to make real things for real people: software that runs on hardware.

## Computer Architecture

A switch is an electrical component that can break an electrical circut&mdash;that is: turn it off. Transistors are semiconducting devices that can act as switches and provide a very clear "on" or "off" signal. Transistors are used to a build logic gates: tiny devices that perform Boolean functions.

### Boolean Logic

In Boolean algebra, there are only two values: true and false. Or one and zero. Or on and off. Boolean functions take one or more inputs and give one output.

The basic operations are AND, OR, and NOT. (Remember these, because you will see them again). AND takes two inputs, and if they're both true, the output is true. OR takes two inputs, and if at least one of them is true, the output is true. NOT takes one input and the output is its opposite.

<code>&and;</code> means AND, so `A AND B` is <code>A&and;B</code>.

<code>&or;</code> means OR, so `A OR B` is <code>A&or;B</code>.

<code>&not;</code> means NOT, so `NOT A` is <code>&not;A</code>.

![Basic Logic Gates](https://github.com/adorableio/YWebCA/wiki/images/logic-gates.gif)

<table>
    <thead>
        <tr>
            <th colspan="2">INputs</th>
            <th colspan="3">OUTputs</th>
        </tr>
        <tr>
            <th>A</th>
            <th>B</th>
            <th>A&and;B</th>
            <th>A&or;B</th>
            <th>&not;A</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>0</td>
            <td>1</td>
        </tr>
        <tr>
            <td>0</td>
            <td>1</td>
            <td>0</td>
            <td>1</td>
            <td></td>
        </tr>
        <tr>
            <td>1</td>
            <td>0</td>
            <td>0</td>
            <td>1</td>
            <td>0</td>
        </tr>
        <tr>
            <td>1</td>
            <td>1</td>
            <td>1</td>
            <td>1</td>
            <td></td>
        </tr>
    </tbody>
</table>

Extra reading: http://en.wikipedia.org/wiki/Boolean_algebra

Believe it or not, these simple functions, strung together by thousands and thousands of teensy logic gates, can create all the logic necessary to build the components of a computer.

### Block Diagram

![Computer System Block Diagram](https://github.com/adorableio/YWebCA/wiki/images/computer-system-diagram.jpg)

Discuss.

## Speaking Electron

So how do you talk to a thing that's made of a big pile of logic gates? With ones and zeroes&mdash;big strings of them that are grouped into instructions called machine language. But while computers can read machine language almost inconceivably quickly and very well, humans are horrible at it. So we invented assembly, a way of writing in machine language that is much more readable.

    DayOfWeekL  PROTO year:DWORD, month:DWORD, day:DWORD
    .data
    monthdata   dword 0,3,2,5,0,3,5,1,4,6,2,4
    .code
    OPTION PROLOGUE:NONE
    OPTION EPILOGUE:NONE
    Align 16
    DayOfWeekL  PROC year:DWORD, month:DWORD, day:DWORD
        mov  ecx, [esp+8]
        mov  edx, [esp+4]
        cmp  ecx, 3
        sbb  edx, 0
        mov  ecx, [monthdata + ecx*4-4]
        mov  eax, edx
        imul edx, 0A3D8h
        add  ecx, [esp+12]
        add  ecx, eax
        shr  eax, 2
        add  eax, ecx
        mov  ecx, [esp]
        mov  [esp+12], ecx
        shr  edx, 22
        sub  eax, edx
        shr  edx, 2
        add  eax, edx
        mov  edx, 24924925h
        mov  ecx, eax
        mul  edx
        mov  eax, ecx
        lea  ecx, [edx+edx*2]
        lea  edx, [ecx+edx*4]
        add  esp, 3*4
        sub  eax, edx
        ret
    DayOfWeekL  ENDP
    OPTION PROLOGUE:PROLOGUEDEF
    OPTION EPILOGUE:EPILOGUEDEF
[An example of x86 assembly that calculates the day of the week for a given date.](http://www.madwizard.org/programming/snippets?id=64)

But still not readable enough. When you write assembly, you have to use a compiler to translate it into machine language. So why not create an even better language that you can compile into assembly and then into machine language? Yay!

    year  = [0, 9999+]
    month = [1, 12]
    day   = [1, 31]
    int dayofweek(int d, int m, int y) {
        static int t[] = { 0, 3, 2, 5, 0, 3, 5, 1, 4, 6, 2, 4 };
        y -= m < 3;
        return ( y + y/4 - y/100 + y/400 + t[m-1] + d) % 7;
    }
[An example of C code that calculates the day of the week for a given date.](http://www.madwizard.org/programming/snippets?id=64)

So now we can write in a language that looks like human math and human logic and still get to machine language. But we have another problem. When we compile that code, it only works on the computer we compiled it for. And on top of that, the compiler *itself* has to be written for a particular computer's machine language (and compilers are pretty complicated projects).

### Enter the Operating System

The purpose of an operating system is to act as an interface between the computer's hardware and whatever programs we want to run. So, instead of programming for a particular computer, we program for an operating system and the OS takes care of delegating instructions to the hardware for us. But how does an operating system know how to talk to every single piece of hardware on the planet? It doesn't.

Firmware is *another* interface, this time, between the hardware and the operating system. It's called "firm" because it's "softer" than hardware but "harder" than software. It lives in the hardware components and speaks a more universal language than the hardware's native language. On the softer side, drivers are bits of software that help operating systems talk to firmware in the most efficient and universal way possible. So now our stack looks like this:

    hardware  <->  firmware  <->  drivers  <->  operating system  <->  applications

### Compiled Languages Versus Interpreted Languages

We have another translation problem: what if you want to write a program that works on lots of operating systems? Then you need a piece of software that can translate your code into something the operating systems want to hear.

A virtual machine is an application that *simulates* computer hardware (so you can compile code for it), but it will always be identical "hardware" no matter which computer you run it on, so your code never has to change or be recompiled. (It's up to the VM programmers to make it compatible with all the OSes.)

An interpreter doesn't have to compile code at all, but instead runs it in real-time, line by line. Interpreters can only read a special group of languages called scripting languages.

## What does this have to do with the Web?

Well, it just so happens that your web browser is an HTML *interpreter*. It's also a CSS interpreter and a JavaScript interpreter. So when you load a web page, your browser is reading lines of code written in these languages and executing them for you in the window.

Web back-ends&mdash;that is to say: the programs that serve web content to your browser&mdash;are written in all sorts of languages, depending on what they do. But web front-ends&mdash;the programs that execute in the browser&mdash;are written in these three: HTML, CSS, and JavaScript.

HTML defines the structure of the web content, CSS defines how it looks, and JavaScript defines how it interacts.

## The Moral of the Story

As you can see, a lot of terribly clever people have done a lot of work over decades in order to help you and me and scientists and artists and your grandma to make computers do math to solve human problems. Because of this, many of the problems we will look to solve in web development are actually already solved. Our job as developers is not to reinvent the wheel but to combine known solutions to create web applications and content. Better yet, *improve* the wheel, and then make your improvement open source and available for others to use.

This means that we have a lot of resources available to help us find and use solutions. The job of this class is to equip you with the knowledge of these resources and how to use them effectively. You don't have to have all the answers, you just have to know how to figure them out. And you have to be able to tell a good solution from a bad one.

This is why we say that programming languages are not for computers, they're for people. They're not for computers to read, they're for *you* to read. They're for your coworkers and friends and the netizens to read. So you should always try to make your code *readable*.

Computer scientists and engineers can make a big fuss about optimizing speed and resource efficiency (and they should&mdash;that's their job), but for the average front-end developer, computer cycles and chunks of memory are cheap. So use them. Use them to make your code easy to read and understand. As you gain experience, you will learn how to make your code pretty for the computer, too.

## Extra Things to Read on Wikipedia

* [computer programming](http://en.wikipedia.org/wiki/Computer_programming)
* [computer engineering](http://en.wikipedia.org/wiki/Computer_engineering)