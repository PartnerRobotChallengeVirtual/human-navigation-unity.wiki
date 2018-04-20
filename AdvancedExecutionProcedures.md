# Advanced Execution Procedures

## How to Create New Environments

### Configuration of Environment

Environments are in the Unity Scene such as "Default_environment" and "Example_environment_01".  
Each environment includes 'Environment', 'GraspableObjects', and 'Locations'.

### Creating new environment

1. Set up a new environment object
    - Duplicate an existing environment in the Unity Scene such as "Default_environment".
    - Change the GameObject name of the environment (e.g., "Default_environment" --> "Environment_01"). The environment name should be unique.
    - Set a tag in the inspector of the environment to "Environment".
1. Modification of layout of the environment
    - Add GameObjects under the 'Environment' as child objects.
    - Change the position and orientation of furniture objects in the environment (e.g., Environment_01/Environment/trashbox_01).
    - (optional) Add components and set parameters for interactable doors and drawers
1. Setup of graspable objects
    - Add GameObjects under 'GraspableObjects' as child objects.
    - Change positons and orientation of the GameObject.
    - Set a unique GameObject name.
    - Add following components:
        - Rigidbody
        - NVR Interactable Item (Script)
1. Setup of destination candidates
    - Duplicate the GameObject such as 'Default_environment/Locations/trashbox_01'.  
  Locations require the HumanNaviPlacementChecker (Script).
    - Set a unique GameObject name.
    - Change the position of the GameObject.
    - Change the size of BoxCollider.
1. Assignment of the environment to the moderator
    - Change 'Size' parameter of 'Environments' in the inspector of Human Navi Moderator.
    - Drag the GameObject of the new environment to an 'Element' in 'Environment'.
1. Modification of the Configuration file
    - Modify the 'taskInfoList' in the HumanNaviConfig.json
