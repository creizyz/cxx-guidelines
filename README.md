### Example C++ code

```cpp
#pragma once

#include <algorithm>
#include <concepts>
#include <span>

namespace geometry
{
  inline constexpr double DEFAULT_SCALE = 1.0;

  struct Position
  {
    double x;
    double y;
    double z;
  };

  struct Displacement
  {
    double dx;
    double dy;
    double dz;
  };

  [[nodiscard]]
  constexpr Position translate(const Position & position, const Displacement & displacement) noexcept
  {
    return {
        .x = position.x + displacement.dx,
        .y = position.y + displacement.dy,
        .z = position.z + displacement.dz,
    };
  }

  [[nodiscard]]
  constexpr double distanceSquared(const Position & lhs, const Position & rhs) noexcept
  {
    const double dx = lhs.x - rhs.x;
    const double dy = lhs.y - rhs.y;
    const double dz = lhs.z - rhs.z;

    return dx * dx + dy * dy + dz * dz;
  }

  template<typename T>
  concept Translatable = requires(const T & value, const Displacement & displacement)
  {
    { translate(value, displacement) } -> std::same_as<T>;
  };

  template<Translatable T>
  constexpr void translateAll(const std::span<T> values, const Displacement & displacement)
  {
    std::ranges::transform(values, values.begin(), [&displacement](const T & value)
    {
      return translate(value, displacement);
    });
  }

  class Trajectory
  {
  public:
    explicit Trajectory(const Position & initialPosition, const double scale = DEFAULT_SCALE) noexcept
      : m_position(initialPosition)
      , m_scale(scale)
    {
    }

    [[nodiscard]]
    Position position() const noexcept
    {
      return m_position;
    }

    void advance(const Displacement & displacement) noexcept
    {
      const Displacement scaledDisplacement{
          .dx = displacement.dx * m_scale,
          .dy = displacement.dy * m_scale,
          .dz = displacement.dz * m_scale,
      };

      m_position = translate(m_position, scaledDisplacement);
    }

  private:
    Position m_position;
    double m_scale;
  };
}
```
