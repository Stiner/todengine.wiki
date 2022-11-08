# TodEngine

## Notice
This wiki page is exported from https://code.google.com/archive/p/todengine/wikis/TodEngine.wiki

## Introduction
Realtime 3D game/visualization engine, framework, toolkit, library and tool for Tool-Oriented Development paradigm, written in C++, scriptable through Python, Lua. Supports D3D for rendering, runs under Windows only.

## Prerequisite
* Visual Studio.NET 2005
* Microsoft DirectX SDK (March 2008)
* Python25
* wxPython
* Boost
* TinyXML

## Compilation
* open $(Python25Dir)/include/pyconfig.h
* find _d.lib
* change_d.lib -> .lib
* find
```
#ifdef _DEBUG
#define Py_DEBUG
#endif
```
* change #ifdef DEBUG -> #ifdef DEBUG

## License
* MIT License