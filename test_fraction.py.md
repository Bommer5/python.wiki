import unittest
from fraction import Fraction 
# Let's create and execute the unittests for the Fraction class.



class TestFraction(unittest.TestCase):
    def test_creation_valid(self):
        f = Fraction(3, 4)
        self.assertEqual(f.numerator, 3)
        self.assertEqual(f.denominator, 4)

    def test_creation_negative_denominator(self):
        f = Fraction(3, -4)
        self.assertEqual(f.numerator, -3)
        self.assertEqual(f.denominator, 4)

    def test_creation_simplify(self):
        f = Fraction(6, 8)
        self.assertEqual(f.numerator, 3)
        self.assertEqual(f.denominator, 4)

    def test_creation_zero_denominator(self):
        with self.assertRaises(ValueError):
            Fraction(3, 0)

    def test_addition(self):
        f1 = Fraction(1, 4)
        f2 = Fraction(1, 4)
        result = f1 + f2
        self.assertEqual(result.numerator, 1)
        self.assertEqual(result.denominator, 2)

    def test_subtraction(self):
        f1 = Fraction(1, 2)
        f2 = Fraction(1, 4)
        result = f1 - f2
        self.assertEqual(result.numerator, 1)
        self.assertEqual(result.denominator, 4)

    def test_multiplication(self):
        f1 = Fraction(2, 3)
        f2 = Fraction(3, 4)
        result = f1 * f2
        self.assertEqual(result.numerator, 1)
        self.assertEqual(result.denominator, 2)

    def test_division(self):
        f1 = Fraction(2, 3)
        f2 = Fraction(3, 4)
        result = f1 / f2
        self.assertEqual(result.numerator, 8)
        self.assertEqual(result.denominator, 9)

    def test_as_mixed_number(self):
        f = Fraction(7, 3)
        self.assertEqual(f.as_mixed_number(), "2 1/3")

    def test_is_zero(self):
        f = Fraction(0, 1)
        self.assertTrue(f.is_zero())

    def test_is_integer(self):
        f = Fraction(4, 2)
        self.assertTrue(f.is_integer())

    def test_is_proper(self):
        f1 = Fraction(1, 3)
        self.assertTrue(f1.is_proper())

    def test_is_unit(self):
        f1 = Fraction(1, 2)
        self.assertTrue(f1.is_unit())
        f2 = Fraction(3, 4)
        self.assertFalse(f2.is_unit())

    def test_invalid_operation(self):
        f1 = Fraction(1, 2)
        with self.assertRaises(TypeError):
            f1 + "invalid"  # Provoque une exception de type, car "invalid" est une string.



# Running the unittests
unittest.TextTestRunner().run(unittest.TestLoader().loadTestsFromTestCase(TestFraction))
