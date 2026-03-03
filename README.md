# data-structure_assignment
Checkpoint
PROBLEM 1
ALGORITHM SumDistinct
    DECLARE Set1[ ], Set2[ ]
    DECLARE n1, n2, i, j
    DECLARE sum ← 0
    DECLARE found

    // Input sizes
    READ n1
    READ n2

    // Input elements of Set1
    FOR i ← 0 TO n1 - 1 DO
        READ Set1[i]
    END_FOR

    // Input elements of Set2
    FOR i ← 0 TO n2 - 1 DO
        READ Set2[i]
    END_FOR

    // Check elements of Set1
    FOR i ← 0 TO n1 - 1 DO
        found ← FALSE
        FOR j ← 0 TO n2 - 1 DO
            IF Set1[i] = Set2[j] THEN
                found ← TRUE
            END_IF
        END_FOR

        IF found = FALSE THEN
            sum ← sum + Set1[i]
        END_IF
    END_FOR

    // Check elements of Set2
    FOR i ← 0 TO n2 - 1 DO
        found ← FALSE
        FOR j ← 0 TO n1 - 1 DO
            IF Set2[i] = Set1[j] THEN
                found ← TRUE
            END_IF
        END_FOR

        IF found = FALSE THEN
            sum ← sum + Set2[i]
        END_IF
    END_FOR

    WRITE sum
END_ALGORITHM
 Example:

Set1 = [3,1,7,9]
Set2 = [2,4,1,9,3]

Distinct elements = 7, 2, 4
Sum = 13

PROBLEM 2
a.) PROCEDURE dot_product(v1[ ], v2[ ], n, VAR ps)
    DECLARE i
    ps ← 0

    FOR i ← 0 TO n - 1 DO
        ps ← ps + (v1[i] * v2[i])
    END_FOR
END_PROCEDURE
b.) ALGORITHM CheckOrthogonal
    DECLARE n, i, pairs
    DECLARE v1[ ], v2[ ]
    DECLARE ps

    READ pairs

    FOR i ← 1 TO pairs DO
        READ n

        // Input first vector
        FOR j ← 0 TO n - 1 DO
            READ v1[j]
        END_FOR

        // Input second vector
        FOR j ← 0 TO n - 1 DO
            READ v2[j]
        END_FOR

        CALL dot_product(v1, v2, n, ps)

        IF ps = 0 THEN
            WRITE "Orthogonal"
        ELSE
            WRITE "Not Orthogonal"
        END_IF

    END_FOR
END_ALGORITHM
c.) FUNCTION dot_product(v1[ ], v2[ ], n)
    DECLARE i, ps ← 0

    FOR i ← 0 TO n - 1 DO
        ps ← ps + (v1[i] * v2[i])
    END_FOR

    RETURN ps
END_FUNCTION
