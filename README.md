# Old Phone Keypad Simulator

[![.NET Build and Test](https://github.com/neylynn/old-phone-keypad/actions/workflows/dotnet.yml/badge.svg)](https://github.com/neylynn/old-phone-keypad/actions)

A C# console application that simulates text input using the multi-tap method of classic mobile phone keypads.

## Structure

* `Program.cs` — Console UI
* `OldPhonePadService.cs` — Business logic for key decoding
* `OldPhonePadApp.Tests/` — xUnit tests

## Features

* Converts old mobile phone keypad input into text messages
* Supports local build and execution
* Automated build and test using GitHub Actions
* Unit tests with xUnit

## Technologies

* C#
* .NET 8.0
* xUnit
* GitHub Actions

## Installation

### Clone the repository

```bash
git clone https://github.com/neylynn/old-phone-keypad.git
cd old-phone-keypad
```

### Build the project

```bash
dotnet build
```

### Run the application

```bash
dotnet run --project OldPhonePadApp
```

### Run tests

```bash
dotnet test
```

## GitHub Actions

The project uses GitHub Actions to automatically build and test the application whenever changes are pushed to the repository.
