This page holds the source code used to create the diagrams used in this wiki. These diagrams are created using [LaTeX](https://en.wikipedia.org/wiki/LaTeX). The following source should reproduce these diagrams.

# Table of Contents
1. [Action System](#action-system-diagrams)
	1. [Periodic Action Buffer Diagram](#periodic-action-buffer-diagram)

# Action System
See [Action System](https://github.com/nlovdahl/Venture-Below/wiki/Action-System).

## Periodic Action Buffer Diagram
```latex
\usepackage{tikz}

\textbf{Periodic Action Buffer:}
\smallskip

\begin{tikzpicture}[>=latex,semithick,scale=2]
    % draw the fills for the buffer
    \fill [green!25] (0:0) -- (-157.5:1) arc [start angle=-157.5,end angle=67.5,radius=1] -- cycle;
    \fill [green!100] (0:0) -- (-112.5:1) arc [start angle=-112.5,end angle=-90,radius=1] -- cycle;
    \fill [green!100] (0:0) -- (-45:1) arc [start angle=-45,end angle=-22.5,radius=1] -- cycle;
    \fill [green!100] (0:0) -- (22.5:1) arc [start angle=22.5,end angle=45,radius=1] -- cycle;
    
    % draw the buffer itself
    \draw [thick] (0,0) circle (1);
    \foreach \angle in {90, 67.5,...,-67.5}
        \draw (\angle:1) -- (\angle-180:1);
    \node [circle,thick,fill=white,draw=black,align=center,minimum size=2.5cm] at (0,0) {};
    
    % draw some arrows to represent pointers
    \draw [<-] (-146.25:1) -- (-146.25:1.25) -- +(-0.333,0) node [left,inner xsep=0.333cm] (BufferStart) {Buffer Start};
    \draw [<-] (56.25:1) -- (56.25:1.25) -- +(0.333,0) node [right,inner xsep=0.333cm] (BufferEnd) {Buffer End};
    \draw [<-] (-101.25:1) -- (-101.25:1.25) -- +(-0.333,0) node [left,inner xsep=0.333cm] (BufferEnd) {First Action Set Marker};
    \draw [<-] (33.75:1) -- (33.75:1.25) -- +(0.333,0) node [right,inner xsep=0.333cm] (BufferEnd) {Last Action Set Marker};
    
    % draw the arrows showing the markers acting as a linked list
    \draw [->] (-101.25:0.63) -- (-101.25:0.4) to [bend right] (-39.375:0.4) -- (-39.375:0.63);
    \draw [->] (-28.125:0.63) -- (-28.125:0.4) to [bend right] (33.75:0.4) -- (33.75:0.63);
\end{tikzpicture}
```
