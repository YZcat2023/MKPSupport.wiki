## Welcome to MKP Support Wiki!
Here you can find some brief introductions and FAQs.

**Table of Contents:**
- [Prerequisites](#Prerequisites)
- [Gluepen](#Gluepen)
- [Mechanism](#Mechanism)
- [Leaking](#Leaking)
- [Contributing](#contributing)
- [License](#license)
- [FAQ](#faq)

---

### Prerequisites
- Orca Slicer 2.3.0-dev
- One 3D printer, either with CoreXY or Cartesian structure is acceptable.
- Sufficient time for debugging

### Gluepen
- The full-cartridge state weighs just under 9g. When left in the docking station without capping the pen and with the air vents unobstructed, it continues to function well for at least 24 hours. This is presumably due to a spring inside the tip of the gel pen. Even when the glue on the ballpoint dries out, the spring retracts when the tip is subjected to external force, allowing the glue to re-wet the ballpoint.

### Mechanism
- The fixation method between the tool head and the gel pen cartridge is magnetic attraction combined with a positioning slot. After testing, the strength of the magnetic attraction is appropriate, making it impossible for it to detach during normal printing. However, in the event of errors such as collisions with the hotbed during debugging, it will detach under significant force to prevent damage to the printer.

### Leaking
- When handling the support surface, the material leaking from the nozzle usually does not fall onto the part. This is because after mounting the gel pen cartridge, the position of the pen tip is closer to the hotbed than the nozzle. However, after the job is completed they should be wiped away to another area, such as by using a sacrifice cube or a wiping component. OrcaSlicer has the functionality to define the print order within layers, so please ensure that this cube is printed before your part.

### Contributing

**How to Contribute:**
- Guidelines for contributing to the project.

**Code of Conduct:**
- Link to the code of conduct.

**Pull Request Process:**
- Steps for submitting a pull request.

### License

- Information about the project's license.
- Example:
    ```markdown
    This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
    ```

### FAQ

**Frequently Asked Questions:**
- List common questions and answers related to the project.

---

### Additional Sections

**Architecture:**
- Describe the overall architecture of the project.

**API Documentation:**
- Details about the project's API if applicable.

**Roadmap:**
- Future plans and features for the project.

**Changelog:**
- Record of major changes and updates in the project.

**Contact:**
- Provide contact information or ways to get support.

---

Feel free to add, remove, or modify sections based on the specific requirements of your project. This template serves as a starting point for creating comprehensive and useful documentation for your GitHub repository.
