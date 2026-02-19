def average(numbers):
    if not numbers:
        return 0
    return sum(numbers) / len(numbers)

if __name__ == "__main__":
    nums = [5, 10, 15, 20]
    print(f"Numbers: {nums}")
    print(f"Average: {average(nums)}")

