# JSON RPC Shared Array Buffer
 
I am beginning to routinely use workers in my JS projects and for low tanecy high repetition tasks I want to avoid postMessage. SharedArrayBuffers using JSON RPC symantics is used by this library to overcome those limitations.

## Usage

- **Library:**  
  Import in code:
  ```ts
  import { myCommand } from "cli-lib-tmp";
  myCommand("Hello programmatically");
  ```

- **Astro UI Example:**  
  See `examples/astro-ui/` for usage in an Astro app.
  ```sh
  cd examples/astro-ui/
  pnpm i 
  pnpm dev 
  ```

  Observe the output in the editor dev console because the library code is called server side in this example.

  


