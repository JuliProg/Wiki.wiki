The classic [GitHub flow](https://guides.github.com/introduction/flow/) is used to edit the chip parameters.<br>

- 1 step.
  - Create a fork from the repository you want to edit

   ![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/ForkRepo.jpg)
- 2 step.
  - Enable GitHub Actions on your fork. (This will automatically test the new chip before merging it with the main repository)
- 3 step.
  - Edit chip parameters .<br>
ONLY !!! **JuliProg/[Chip_name]/[Chip_name]/ChipAssembly.cs** file need to edit .The project is written in C #. You can edit the code directly through the Web browser, or clone the repository on a local computer and do it in your usual editor (Visual Studio, VS Code and others) .<br>
Commit changes to your fork .On the Actions tab in the your fork, make sure the "ChipUpdate" workflow is working correctly (should be checked green).

   ![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/workflow_ChipUpdate_OK.jpg)
  
- 4 step.
  - If all went well, set Pull Request to base repo