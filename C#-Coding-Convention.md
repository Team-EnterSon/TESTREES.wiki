# Coding Convention for C♯

## C♯
~~~csharp
// PascalCase for class
public class Sample
{
		// use tab for indentation instead of spaces

	// Pascal case for public fields and properties
	public int Foo { get; private set; } = default(int);
	public bool Galbisal = false;

	// _camelCase for private fields and properties
	private int _fooFoo { get; set; } = default(int); // initial value of fields and properties must be assigned
	private string _hoolala = "hello";

	// SNAKE_UPPER_CASE for const fields
	// But recommend 'readonly' than 'const' when it's possible
	// and do not leave path literals in source code
	public static const string RESOURCE_PATH_FOR_SAMPLE = "C:/windows/system32/";

	// PascalCase for enum typename
	public enum SkillType
	{
		// '0' must be assigned
		kUndefined  = 0,
		kHammerSmash,
		kAirStrike,
	}

	// Pascal case for public and internal methods
	public void PrintAllSkillTypes()
	{
		// NOTE(sorae): When create an annotation, leave your nickname together
		// TODO(sorae): TODO for TODO
		// FIXME(sorae): FIXME for FIXME
		System.Enum.GetValues(typeof(SkillType))
			.ForEach(eachType => printType(eachType));
	}

	// camelCase for method parameters
	private void printType(SkillType type)
	{
		System.Console.WriteLine(type);
	}

	// PascalCase for struct
	public struct SomeBundle
	{
		public string Name;
		public int Age;
	}
}
~~~