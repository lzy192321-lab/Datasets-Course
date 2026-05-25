# AGENTS.md

## Cursor Cloud specific instructions

This is an academic dataset repository (`Datasets-Course`) containing benchmark datasets and one reference solver implementation (APSPark). There is no traditional web application, CI/CD, or test suite.

### Repository structure

- `4.1–4.3, 4.5–4.6`: Static dataset directories (text files, `.tsp` files). No code to run.
- `4.4 All-Pairs Shortest-Paths Solver/`: The only runnable code — a PySpark-based All-Pairs Shortest-Paths solver.

### Running the APSPark solver

1. Set Spark environment:
   ```
   export SPARK_HOME=/home/ubuntu/.local/lib/python3.12/site-packages/pyspark
   export PATH=$SPARK_HOME/bin:$PATH
   ```
2. Package helper modules (one-time): `bash pack.sh` from the `4.4 All-Pairs Shortest-Paths Solver/` directory.
3. Run the solver in local mode:
   ```
   cd "4.4 All-Pairs Shortest-Paths Solver"
   spark-submit --master "local[2]" --py-files ./APSPark.zip ./APSPark.py \
     -n 8192 -b 2048 -p 4 -F md -S im -f data/er8K-0.01.txt -o out
   ```

### Caveats

- The full 8192-node test takes ~4–5 minutes in local Spark mode on a single machine.
- `spark-submit` is located inside the pip-installed `pyspark` package; `SPARK_HOME` and `PATH` must be exported.
- Java 21 (OpenJDK) is pre-installed and works with PySpark 4.x.
- The C++ graph generator (`data/Ggen`) requires `libboost-graph-dev` to compile (`make` in the `data/` subdirectory).

### Lint / Test / Build

- **No formal linter or test suite** exists in this repository.
- The "build" step is compiling `Ggen.cpp` via `make` in `4.4 All-Pairs Shortest-Paths Solver/data/`.
- The "test" is running the APSPark solver end-to-end as shown above and verifying the `_SUCCESS` marker appears in the output directory.
